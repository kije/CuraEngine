# CuraEngine API Overview

CuraEngine is the slicing engine behind Ultimaker Cura. It takes 3D models and print settings as input and produces G-code instructions for 3D printers. This document describes the communication interfaces and plugin APIs that allow external tools to integrate with CuraEngine.

## Table of Contents

- [Architecture Summary](#architecture-summary)
- [Communication Interfaces](#communication-interfaces)
  - [Arcus Socket Protocol](#arcus-socket-protocol)
  - [Command Line Interface](#command-line-interface)
  - [Emscripten (WebAssembly)](#emscripten-webassembly)
- [Protobuf Message Schema](#protobuf-message-schema)
  - [Slice Request](#slice-request)
  - [Engine Responses](#engine-responses)
- [Plugin System (gRPC)](#plugin-system-grpc)
  - [Slot Architecture](#slot-architecture)
  - [Available Slots](#available-slots)
  - [Plugin Lifecycle](#plugin-lifecycle)
  - [Broadcast System](#broadcast-system)
- [Build Configuration](#build-configuration)
- [Key Source Files](#key-source-files)

---

## Architecture Summary

CuraEngine exposes its functionality through three communication backends, all implementing a common abstract interface (`Communication`). The primary integration path used by Ultimaker Cura is the **Arcus socket protocol**, which exchanges Protobuf-encoded messages over a network socket. A **gRPC-based plugin system** allows external processes to hook into specific points of the slicing pipeline.

```
                    ┌──────────────────────┐
                    │   Cura Front-End     │
                    │  (or other client)   │
                    └──────────┬───────────┘
                               │ Arcus socket (Protobuf)
                               ▼
┌─────────────┐    ┌──────────────────────┐    ┌──────────────────┐
│  CLI / JSON  │───▶│     CuraEngine       │◀───│  gRPC Plugins    │
│  (files)     │    │  (Application        │    │  (external       │
└─────────────┘    │   singleton)         │    │   processes)     │
                    └──────────────────────┘    └──────────────────┘
                               │
                               ▼
                         G-code output
```

---

## Communication Interfaces

All communication backends implement the abstract `Communication` class defined in `include/communication/Communication.h`. This interface defines methods for receiving slice commands, sending progress updates, transmitting layer visualization data, and outputting G-code.

### Abstract Interface

Key methods on `Communication`:

| Method | Purpose |
|--------|---------|
| `hasSlice()` | Check if there are more slices queued |
| `isSequential()` | Whether G-code must be sent in order (start to finish) |
| `sliceNext()` | Retrieve and execute the next slice command |
| `sendProgress(double)` | Report slicing progress (0.0 to 1.0) |
| `sendLayerComplete(layer_nr, z, thickness)` | Signal that a layer's visualization data is complete |
| `sendLineTo(type, to, width, thickness, velocity)` | Send a path segment for layer visualization |
| `sendCurrentPosition(position)` | Indicate the current print head position |
| `setExtruderForSend(extruder)` | Set the active extruder for subsequent path data |
| `setLayerForSend(layer_nr)` | Set the active layer for subsequent path data |
| `sendOptimizedLayerData()` | Send finalized layer data after path optimization |
| `sendPrintTimeMaterialEstimates()` | Send time and material usage estimates |
| `beginGCode()` | Signal the start of G-code output |
| `flushGCode()` | Flush buffered G-code to the recipient |
| `sendGCodePrefix(prefix)` | Send the G-code header (with replacement variables) |
| `sendSliceUUID(uuid)` | Send the unique identifier for this slice |
| `sendFinishedSlicing()` | Signal that slicing is complete |

### Arcus Socket Protocol

**File:** `include/communication/ArcusCommunication.h`

This is the primary communication channel used by Ultimaker Cura. It uses the [libArcus](https://github.com/Ultimaker/libArcus) library to establish a bidirectional socket connection, exchanging Protocol Buffer messages defined in `Cura.proto`.

**Key characteristics:**
- Connects to a host via IP address and port (`connect(ip, port)`)
- Non-sequential output: G-code can be sent out of order, allowing statistics in the start G-code to be more accurate
- Uses a `PathCompiler` (PIMPL pattern) to compile path data into Protobuf messages
- Relies on a `Listener` class (`include/communication/Listener.h`) that extends `Arcus::SocketListener`

**Typical flow:**

1. Cura front-end starts CuraEngine with `connect <ip> <port>`
2. CuraEngine connects via Arcus socket
3. Front-end sends a `Slice` message containing mesh data, settings, and plugin configuration
4. CuraEngine processes the slice and sends back:
   - `Progress` messages during slicing
   - `LayerOptimized` / `PathSegment` messages for layer visualization
   - `PrintTimeMaterialEstimates` with time/material data
   - `GCodeLayer` messages with G-code output
   - `GCodePrefix` with the G-code header
   - `SliceUUID` with the slice identifier
   - `SlicingFinished` when done

### Command Line Interface

**File:** `include/communication/CommandLine.h`

For standalone operation without Cura's front-end. Accepts JSON settings files and mesh data as command line arguments; outputs G-code to stdout.

**Key characteristics:**
- Sequential output: G-code must be emitted from start to finish
- Loads settings from JSON files with inheritance support (`loadJSON`, `findDefinitionFile`)
- Layer visualization methods are no-ops (no GUI to display them)
- Progress is logged to stderr

**Usage:**
```
CuraEngine slice -j <settings.json> -l <model.stl> -o <output.gcode>
```

### Emscripten (WebAssembly)

**File:** `include/communication/EmscriptenCommunication.h`

Extends `CommandLine` for browser-based environments. Adds JavaScript callback handlers for progress reporting, slice information, and engine version/hash.

**Key characteristics:**
- Non-sequential output (unlike its `CommandLine` parent)
- Supports JavaScript handler callbacks for `progress`, `gcode_header`, `slice_info`, and `engine_info`
- Compiled with the `__EMSCRIPTEN__` flag

---

## Protobuf Message Schema

The complete Protobuf schema is defined in `Cura.proto` (package `cura.proto`).

### Slice Request

The `Slice` message is the top-level request sent from the front-end to CuraEngine:

```protobuf
message Slice {
    repeated ObjectList object_lists = 1;  // Meshgroups to print sequentially
    SettingList global_settings = 2;       // Global print settings
    repeated Extruder extruders = 3;       // Per-extruder settings
    repeated SettingExtruder limit_to_extruder = 4;  // Setting inheritance rules
    repeated EnginePlugin engine_plugins = 5;        // Plugin configuration
    string sentry_id = 6;                  // Anonymous error tracking ID
    string cura_version = 7;              // Cura version string
    optional string project_name = 8;     // Project name
    optional string user_name = 9;        // Digital Factory account name
}
```

**Object data** (within `ObjectList` > `Object`):

| Field | Type | Description |
|-------|------|-------------|
| `vertices` | bytes | Array of 3 floats (x, y, z) per vertex |
| `normals` | bytes | Array of 3 floats per normal |
| `indices` | bytes | Array of ints referencing vertices |
| `settings` | Setting[] | Per-object setting overrides |
| `name` | string | Mesh name |
| `uv_coordinates` | bytes | Array of 2 floats per UV coordinate |
| `texture` | bytes | PNG-encoded texture data |

**Settings** are key-value pairs where `name` is the internal setting key and `value` is the serialized setting value as bytes.

### Engine Responses

| Message | Purpose |
|---------|---------|
| `Progress` | Slicing progress as a float (0.0-1.0) |
| `LayerOptimized` | Optimized layer data with `PathSegment` entries |
| `PathSegment` | Line segments with extruder, points, line type, width, thickness, and feedrate |
| `GCodeLayer` | Raw G-code bytes for one layer |
| `PrintTimeMaterialEstimates` | Per-feature print time breakdown and per-extruder material estimates |
| `GCodePrefix` | G-code header with template variables |
| `SliceUUID` | Unique slice identifier for analytics |
| `SlicingFinished` | Empty message signaling completion |

**Print feature types** used in `Polygon.Type` and `PathSegment`:

| Type | ID | Description |
|------|----|-------------|
| `NoneType` | 0 | Unclassified |
| `Inset0Type` | 1 | Outer wall |
| `InsetXType` | 2 | Inner wall(s) |
| `SkinType` | 3 | Top/bottom skin |
| `SupportType` | 4 | Support structure |
| `SkirtType` | 5 | Skirt/brim |
| `InfillType` | 6 | Infill |
| `SupportInfillType` | 7 | Support infill |
| `MoveUnretracted` | 8 | Travel move (no retraction) |
| `MoveRetracted` | 9 | Travel move (retracted) |
| `SupportInterfaceType` | 10 | Support interface |
| `PrimeTowerType` | 11 | Prime tower |

---

## Plugin System (gRPC)

CuraEngine supports external plugins that communicate over gRPC. Plugins are separate processes that register for specific "slots" in the slicing pipeline, allowing them to modify or generate data at well-defined extension points.

**Dependencies:** `asio-grpc`, `gRPC`, `curaengine_grpc_definitions`

### Slot Architecture

The plugin system is built around several key components:

- **`PluginProxy`** (`include/plugins/pluginproxy.h`): A template class that manages the gRPC connection to a single plugin. Handles the handshake, request/response conversion, and error handling. Uses `boost::asio` coroutines for async communication with a default 5-minute timeout.

- **`SlotProxy`** (`include/plugins/slotproxy.h`): Wraps multiple `PluginProxy` instances for a given slot, supporting plugin chaining and default behavior fallback.

- **`Registry`** (`include/plugins/slots.h`): A type-list-based registry that maps slot IDs to their `SlotProxy` instances. Accessed via a singleton (`SingletonRegistry`).

- **Converters** (`include/plugins/converters.h`): Bidirectional converters between CuraEngine's native C++ types and Protobuf messages for each slot.

### Available Slots

Slots are grouped by operation type. Their IDs are defined in both `Cura.proto` and `include/plugins/slots.h`:

| Slot | ID | Category | Description |
|------|----|----------|-------------|
| `SETTINGS_BROADCAST` | 0 | Broadcast | Receives the full `Slice` message settings |
| `SIMPLIFY_MODIFY` | 100 | Modify | Simplifies polygons (walls, skins, etc.) |
| `POSTPROCESS_MODIFY` | 101 | Modify | Post-processes generated G-code strings |
| `INFILL_MODIFY` | 102 | Modify | Modifies infill patterns |
| `GCODE_PATHS_MODIFY` | 103 | Modify | Modifies G-code paths before export |
| `INFILL_GENERATE` | 200 | Generate | Generates custom infill patterns |

**ID ranges:**
- 0-99: Broadcast slots
- 100-199: Modify slots (transform existing data)
- 200-299: Generate slots (create new data)

### Plugin Lifecycle

1. **Registration:** The `Slice` message includes an `engine_plugins` field listing the plugins to load (each with slot ID, address, port, name, and version). CuraEngine calls `slots::instance().connect()` to register plugins.

2. **Handshake:** When a `PluginProxy` is constructed, it performs a gRPC handshake with the plugin:
   - Sends: slot ID, slot version, engine UUID, plugin name, and version
   - Receives: plugin metadata, version range, and broadcast subscriptions
   - The `Validator` verifies compatibility

3. **Invocation:** During slicing, the engine calls `generate()` or `modify()` on the appropriate slot:
   - **`generate(args...)`**: Requests the plugin to create new data (e.g., infill patterns)
   - **`modify(original_value, args...)`**: Requests the plugin to transform existing data (e.g., simplify polygons, post-process G-code)

4. **Data conversion:** Request and response converters handle the translation between native C++ types and Protobuf messages:

   | Slot | Request Input | Response Output |
   |------|---------------|-----------------|
   | `SIMPLIFY_MODIFY` | `Shape` + resolution/deviation params | `Shape` |
   | `POSTPROCESS_MODIFY` | `std::string` (G-code) | `std::string` (G-code) |
   | `INFILL_GENERATE` | `Shape` (contour) + pattern + settings + Z | `(VariableWidthLines, Shape, OpenLinesSet)` |
   | `GCODE_PATHS_MODIFY` | `vector<GCodePath>` + extruder + layer | `vector<GCodePath>` |

5. **Error handling:** If a gRPC call fails, `PluginProxy` throws `exceptions::RemoteException` with the slot info and error message.

### Broadcast System

Plugins can subscribe to broadcast events during the handshake. Currently, the only broadcast is `SETTINGS_BROADCAST` (slot 0), which sends the full slice settings to all subscribed plugins at the start of slicing.

The broadcast is triggered via `slots::instance().broadcast<v0::SlotID::SETTINGS_BROADCAST>(...)`, which iterates through all registered plugins and calls those that have subscribed.

### gRPC Metadata

Each gRPC call includes metadata headers:
- `cura-engine-uuid`: The unique engine instance identifier
- `cura-thread-id`: The calling thread's ID

### Plugin Configuration in Slice

Plugins are configured in the `Slice` message via `EnginePlugin` entries:

```protobuf
message EnginePlugin {
    SlotID id = 1;       // Which slot this plugin fills
    string address = 2;  // Host address
    uint32 port = 3;     // Port number
    string plugin_name = 4;
    string plugin_version = 5;
}
```

---

## Build Configuration

CuraEngine build options that affect the API surface (defined in `CMakeLists.txt`):

| Option | Default | Description |
|--------|---------|-------------|
| `ENABLE_ARCUS` | ON | Enables libArcus socket communication with Cura |
| `ENABLE_PLUGINS` | ON | Enables the gRPC plugin system |
| `ENABLE_REMOTE_PLUGINS` | OFF | Enables secure remote plugin connections |

When `ENABLE_ARCUS` is ON, `Cura.proto` is compiled with `protobuf_generate_cpp`. When `ENABLE_PLUGINS` is ON, the gRPC definitions from `curaengine_grpc_definitions` are used.

When `ENABLE_PLUGINS` is OFF, stub implementations in `include/plugins/slots.h` provide no-op fallbacks so the engine compiles and runs without plugin support (all `modify` calls pass through data unchanged, `broadcast` and `connect` do nothing).

---

## Key Source Files

| File | Purpose |
|------|---------|
| `Cura.proto` | Protobuf schema for Cura-Engine communication |
| `include/communication/Communication.h` | Abstract communication interface |
| `include/communication/ArcusCommunication.h` | Arcus socket implementation |
| `include/communication/CommandLine.h` | CLI/JSON file implementation |
| `include/communication/EmscriptenCommunication.h` | WebAssembly implementation |
| `include/communication/Listener.h` | Arcus socket listener |
| `include/communication/SliceDataStruct.h` | Layer data buffer for Arcus |
| `include/plugins/pluginproxy.h` | gRPC plugin client proxy |
| `include/plugins/slotproxy.h` | Slot proxy with plugin chaining |
| `include/plugins/slots.h` | Slot definitions and registry |
| `include/plugins/converters.h` | Protobuf message converters |
| `include/plugins/metadata.h` | Plugin/slot metadata structures |
| `include/plugins/broadcasts.h` | Broadcast messaging infrastructure |
| `include/plugins/validator.h` | Plugin version validation |
| `include/plugins/exception.h` | Plugin exception types |
| `include/Application.h` | Application singleton and entry point |
| `src/main.cpp` | Main entry point |

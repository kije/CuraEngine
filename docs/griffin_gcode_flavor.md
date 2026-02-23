# Griffin GCode Flavor Implementation

This document describes how the Griffin GCode flavor is implemented in
CuraEngine. Griffin is a Marlin-based GCode dialect designed for Ultimaker
printers with multiple extruder trains. A closely related variant called
**Cheetah** extends Griffin with a jerk-limited motion planner.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Enum Definition and the Cheetah Variant](#2-enum-definition-and-the-cheetah-variant)
3. [Configuration and Initialization](#3-configuration-and-initialization)
4. [File Header Generation](#4-file-header-generation)
5. [Startup Sequence](#5-startup-sequence)
6. [Temperature Handling](#6-temperature-handling)
7. [Prime Blob and Priming](#7-prime-blob-and-priming)
8. [Extruder Character and Extrusion Mode](#8-extruder-character-and-extrusion-mode)
9. [Retraction](#9-retraction)
10. [Tool Changes](#10-tool-changes)
11. [Jerk Control](#11-jerk-control)
12. [Acceleration](#12-acceleration)
13. [Build Volume Temperature](#13-build-volume-temperature)
14. [Fan Control](#14-fan-control)
15. [Line Endings](#15-line-endings)
16. [Settings Reference](#16-settings-reference)
17. [Test Coverage](#17-test-coverage)
18. [Source File Reference](#18-source-file-reference)
19. [Behavioral Comparison with Other Flavors](#19-behavioral-comparison-with-other-flavors)

---

## 1. Overview

Griffin is one of ten GCode flavors supported by CuraEngine (enum value `6` in
`EGCodeFlavor`). It is the flavor used by Ultimaker 3, Ultimaker S-series, and
other Ultimaker multi-extruder printers.

Key characteristics:

- **Marlin-based** -- uses G0 for travel moves, G1 for extrusion.
- **Linear extrusion** -- E values are in mm of filament (not volumetric mm^3).
- **Per-train E values** -- each extruder train maintains its own E axis state.
- **G1 retraction** -- retraction uses G1 with negative E, not G10/G11 firmware
  retraction.
- **M227 initialization** -- used to initialize a single extrusion train.
- **G280 priming** -- a Griffin-specific firmware command to perform a prime blob
  maneuver.
- **Structured header** -- the GCode file begins with a machine-readable header
  block delimited by `;START_OF_HEADER` and `;END_OF_HEADER`.
- **Start/end code** -- user-supplied start and end GCode is included.

The **Cheetah** variant (enum value `61`) inherits all Griffin behavior but
replaces Marlin-style instantaneous jerk (`M205`) with a real-jerk-limited
motion profile (`M215`), measured in m/s^3.

---

## 2. Enum Definition and the Cheetah Variant

**File:** `include/settings/EnumSettings.h:152-230`

The `EGCodeFlavor` enum defines all supported flavors:

```cpp
enum class EGCodeFlavor
{
    MARLIN = 0,
    ULTIGCODE = 1,
    MAKERBOT = 2,
    BFB = 3,
    MACH3 = 4,
    MARLIN_VOLUMATRIC = 5,
    GRIFFIN = 6,        // Marlin-based, multi-extruder-train
    CHEETAH = 61,       // Griffin + jerk-limited motion planner
    REPETIER = 7,
    REPRAP = 8,
    PLUGIN = 9,
};
```

The code comment on `GRIFFIN` reads:

> Griffin flavored is Marlin based GCode. This is a type of RepRap used for
> machines with multiple extruder trains. G0 for moves, G1 for extrusion.
> E values give mm of filament extrusion. E values are stored separately per
> extruder train. Retraction is done on E values with G1. Start/end code is
> added. M227 is used to initialize a single extrusion train.

The code comment on `CHEETAH` reads:

> Cheetah flavored is Griffin based, but with the Cheetah planner. This means
> it has a jerk-limited motion profile based on real jerk (instead of Marlin's
> jump). The jerk value is set using M215 in m/s^3.

Throughout the codebase, Griffin and Cheetah are almost always handled together
in the same `case` branches or `if` conditions. The only place they diverge is
in jerk command generation (`writeJerk()`).

---

## 3. Configuration and Initialization

### 3.1 Setting Name

The flavor is selected via the `machine_gcode_flavor` setting, which is a string
that is parsed into the enum at runtime.

### 3.2 String-to-Enum Parsing

**File:** `src/settings/Settings.cpp:373-400`

```cpp
template<>
EGCodeFlavor Settings::get<EGCodeFlavor>(const std::string& key) const
{
    const std::string& value = get<std::string>(key);
    switch (hash_enum(value))
    {
    case "Griffin"_sw:
        return EGCodeFlavor::GRIFFIN;
    case "Cheetah"_sw:
        return EGCodeFlavor::CHEETAH;
    // ... other flavors ...
    }
}
```

The string `"Griffin"` maps to `EGCodeFlavor::GRIFFIN` and `"Cheetah"` maps to
`EGCodeFlavor::CHEETAH`.

### 3.3 Runtime Application

**File:** `src/gcodeExport.cpp:85`

During `GCodeExport::preSetup()`, the flavor is read from the current mesh
group settings and applied:

```cpp
setFlavor(mesh_group->settings.get<EGCodeFlavor>("machine_gcode_flavor"));
```

### 3.4 `setFlavor()` Side Effects

**File:** `src/gcodeExport.cpp:375-399`

When `setFlavor()` is called, it configures two related properties:

1. **Extruder character**: Griffin uses `'E'` (same as most flavors). Only
   `MACH3` uses `'A' + n`.
2. **Volumetric mode**: Griffin is **not** volumetric (`is_volumetric_ = false`).
   Only `ULTIGCODE` and `MARLIN_VOLUMATRIC` enable volumetric mode.

---

## 4. File Header Generation

**File:** `src/gcodeExport.cpp:205-295`
**Method:** `GCodeExport::getFileHeader()`

Griffin and Cheetah produce a structured, machine-readable header that is
fundamentally different from all other flavors. Other flavors emit a simple
`;FLAVOR:` / `;TIME:` header, while Griffin emits a full metadata block.

### 4.1 Header Structure

The header is delimited by `;START_OF_HEADER` and `;END_OF_HEADER` comments.
Between them, the following fields are emitted in order:

#### Global Fields

| Field | Example | Description |
|-------|---------|-------------|
| `;START_OF_HEADER` | | Opening delimiter |
| `;HEADER_VERSION:0.1` | `0.1` | Header format version |
| `;FLAVOR:Griffin` | `Griffin` or `Cheetah` | Flavor string from `flavorToString()` |
| `;GENERATOR.NAME:Cura_SteamEngine` | | Generator identifier |
| `;GENERATOR.VERSION:x.y.z` | | Value of `CURA_ENGINE_VERSION` |
| `;GENERATOR.BUILD_DATE:YYYY-MM-DD` | `2024-01-15` | Build date in dashed format |
| `;TARGET_MACHINE.NAME:...` | `Ultimaker S5` | Machine name (transliterated) |

#### Per-Extruder Fields (for each used extruder)

| Field | Description |
|-------|-------------|
| `;EXTRUDER_TRAIN.<N>.INITIAL_TEMPERATURE:<T>` | Initial nozzle temperature |
| `;EXTRUDER_TRAIN.<N>.MATERIAL.VOLUME_USED:<V>` | Filament volume in mm^3 (if available) |
| `;EXTRUDER_TRAIN.<N>.MATERIAL.GUID:<guid>` | Material GUID (if available and non-empty) |
| `;EXTRUDER_TRAIN.<N>.NOZZLE.DIAMETER:<D>` | Nozzle diameter from `machine_nozzle_size` |
| `;EXTRUDER_TRAIN.<N>.NOZZLE.NAME:<name>` | Nozzle identifier from `machine_nozzle_id` |

#### Build Plate and Volume

| Field | Condition | Description |
|-------|-----------|-------------|
| `;BUILD_PLATE.INITIAL_TEMPERATURE:<T>` | Always | Initial bed temperature |
| `;BUILD_VOLUME.TEMPERATURE:<T>` | Only if `machine_heated_build_volume` | Build volume temperature |

#### Print Metadata

| Field | Description |
|-------|-------------|
| `;PRINT.TIME:<seconds>` | Estimated total print time (if available) |
| `;PRINT.GROUPS:<N>` | Number of mesh groups |
| `;PRINT.SIZE.MIN.X:<mm>` | Bounding box minimum X |
| `;PRINT.SIZE.MIN.Y:<mm>` | Bounding box minimum Y |
| `;PRINT.SIZE.MIN.Z:<mm>` | Bounding box minimum Z |
| `;PRINT.SIZE.MAX.X:<mm>` | Bounding box maximum X |
| `;PRINT.SIZE.MAX.Y:<mm>` | Bounding box maximum Y |
| `;PRINT.SIZE.MAX.Z:<mm>` | Bounding box maximum Z |
| `;SLICE_UUID:<uuid>` | Unique identifier for this slice |

#### PPR Fields (Print Process Reporting)

When `ppr_enable` is `true`, additional fields are emitted:

| Field | Description |
|-------|-------------|
| `;PPR_ENABLE:TRUE` | PPR is enabled |
| `;EXTRUDER_TRAIN.<N>.PPR_FLOW_WARNING:<V>` | Flow warning threshold |
| `;EXTRUDER_TRAIN.<N>.PPR_FLOW_LIMIT:<V>` | Flow anomaly limit |
| `;EXTRUDER_TRAIN.<N>.PPR_PRINTING_TEMPERATURE_WARNING:<V>` | Temp warning threshold |
| `;EXTRUDER_TRAIN.<N>.PPR_PRINTING_TEMPERATURE_LIMIT:<V>` | Temp anomaly limit |
| `;PPR_BUILD_VOLUME_TEMPERATURE_WARNING:<V>` | Build volume temp warning |
| `;PPR_BUILD_VOLUME_TEMPERATURE_LIMIT:<V>` | Build volume temp limit |

#### Closing Delimiter

| Field | Description |
|-------|-------------|
| `;END_OF_HEADER` | Closing delimiter |

### 4.2 Example Griffin Header

```gcode
;START_OF_HEADER
;HEADER_VERSION:0.1
;FLAVOR:Griffin
;GENERATOR.NAME:Cura_SteamEngine
;GENERATOR.VERSION:5.6.0
;GENERATOR.BUILD_DATE:2024-01-15
;TARGET_MACHINE.NAME:Ultimaker S5
;EXTRUDER_TRAIN.0.INITIAL_TEMPERATURE:210
;EXTRUDER_TRAIN.0.MATERIAL.VOLUME_USED:12345
;EXTRUDER_TRAIN.0.MATERIAL.GUID:aaaabbbb-cccc-dddd-eeee-ffffffffffff
;EXTRUDER_TRAIN.0.NOZZLE.DIAMETER:0.4
;EXTRUDER_TRAIN.0.NOZZLE.NAME:AA 0.4
;EXTRUDER_TRAIN.1.INITIAL_TEMPERATURE:190
;EXTRUDER_TRAIN.1.MATERIAL.VOLUME_USED:6789
;EXTRUDER_TRAIN.1.MATERIAL.GUID:11112222-3333-4444-5555-666677778888
;EXTRUDER_TRAIN.1.NOZZLE.DIAMETER:0.4
;EXTRUDER_TRAIN.1.NOZZLE.NAME:BB 0.4
;BUILD_PLATE.INITIAL_TEMPERATURE:60
;BUILD_VOLUME.TEMPERATURE:40
;PRINT.TIME:3600
;PRINT.GROUPS:1
;PRINT.SIZE.MIN.X:10.5
;PRINT.SIZE.MIN.Y:10.5
;PRINT.SIZE.MIN.Z:0
;PRINT.SIZE.MAX.X:200.5
;PRINT.SIZE.MAX.Y:200.5
;PRINT.SIZE.MAX.Z:150.0
;SLICE_UUID:abcdef01-2345-6789-abcd-ef0123456789
;END_OF_HEADER
```

### 4.3 Comparison with Other Flavors

Non-Griffin flavors produce a much simpler header:

```gcode
;FLAVOR:Marlin
;TIME:3600
;Filament used: 1.234m
```

---

## 5. Startup Sequence

**File:** `src/gcodeExport.cpp:695-780`
**Method:** `GCodeExport::processStartingCode()`

The startup sequence for Griffin differs from other flavors in several important
ways.

### 5.1 Flow Overview

For **Griffin/Cheetah**, the startup proceeds as:

1. Write file header (if first mesh group)
2. Write `;Generated with Cura_SteamEngine ...` comment
3. Write `T<N>` tool-select command for start extruder (**before** start gcode)
4. Write user-provided `machine_start_gcode`
5. Set absolute extrusion mode
6. Handle shared nozzle reset (if applicable)
7. Write build volume temperature (if heated build volume)
8. Call `startExtruder(start_extruder_nr)`
9. Call `processInitialLayerTemperature()` -- wait for start extruder
10. Call `writePrimeTrain()` -- emit `G280` priming command
11. Call `writeRetraction()` -- retract after prime

For **other flavors** (Marlin, RepRap, etc.), steps 3 and 9-11 differ:

- Step 3: calls `processInitialLayerTemperature()` instead of just `T<N>`
- Steps 9-11: replaced by a simpler `resetExtrusionValue()` + `writeRetraction()`

### 5.2 Key Differences

**Tool selection before start gcode** (`src/gcodeExport.cpp:712-717`):

```cpp
if (getFlavor() == EGCodeFlavor::GRIFFIN || getFlavor() == EGCodeFlavor::CHEETAH)
{
    std::ostringstream tmp;
    tmp << "T" << start_extruder_nr;
    writeLine(tmp.str().c_str());
}
```

Griffin writes a bare `T<N>` command before the start gcode runs, while other
flavors handle tool selection inside `processInitialLayerTemperature()`.

**Extruder train initialization** (`src/gcodeExport.cpp:753-761`):

```cpp
else if (getFlavor() == EGCodeFlavor::GRIFFIN || getFlavor() == EGCodeFlavor::CHEETAH)
{
    ExtruderTrain& train = Application::getInstance().current_slice_->scene.extruders[start_extruder_nr];
    processInitialLayerTemperature(storage, start_extruder_nr);
    writePrimeTrain(train.settings_.get<Velocity>("speed_travel"));
    should_prime_extruder = false;
    const RetractionConfig& retraction_config = storage.retraction_wipe_config_per_extruder[start_extruder_nr].retraction_config;
    writeRetraction(retraction_config);
}
```

After `startExtruder()`, Griffin initializes the extruder train by heating,
priming (G280), and retracting. The `should_prime_extruder` flag is set to
`false` because priming has already been handled.

**Skipped generic retraction** (`src/gcodeExport.cpp:767-777`):

```cpp
if (getFlavor() != EGCodeFlavor::GRIFFIN && getFlavor() != EGCodeFlavor::CHEETAH)
{
    if (mesh_group_settings.get<bool>("retraction_enable"))
    {
        resetExtrusionValue();
        writeRetraction(storage.retraction_wipe_config_per_extruder[start_extruder_nr].retraction_config);
    }
}
```

Griffin skips the generic post-startup extrusion reset and retraction because it
has already done its own retraction sequence after the prime.

---

## 6. Temperature Handling

### 6.1 Initial Temperature

**File:** `src/gcodeExport.cpp:168-175`
**Method:** `GCodeExport::setInitialTemp()`

```cpp
void GCodeExport::setInitialTemp(int extruder_nr, double temp)
{
    extruder_attr_[extruder_nr].initial_temp_ = temp;
    if (flavor_ == EGCodeFlavor::GRIFFIN || flavor_ == EGCodeFlavor::CHEETAH || flavor_ == EGCodeFlavor::ULTIGCODE)
    {
        extruder_attr_[extruder_nr].current_temperature_ = temp;
    }
}
```

For Griffin, Cheetah, and UltiGCode, the `current_temperature_` tracker is
immediately set to the initial temperature. This reflects the assumption that
the firmware has already begun heating the nozzle before the GCode starts
executing. This prevents CuraEngine from emitting redundant M104/M109 commands
for the initial temperature.

### 6.2 Initial Layer Temperature Processing

**File:** `src/gcodeExport.cpp:870-903`
**Method:** `GCodeExport::processInitialLayerTemperature()`

```cpp
switch (getFlavor())
{
case EGCodeFlavor::ULTIGCODE:
    return;  // UltiGCode does nothing
case EGCodeFlavor::GRIFFIN:
case EGCodeFlavor::CHEETAH:
    wait_start_extruder = true;  // Always wait for start extruder
    break;
default:
    // Other flavors: write T<N> tool select here
    break;
}
```

Griffin sets `wait_start_extruder = true`, meaning that the start extruder will
always get an M109 (wait-for-temperature) command instead of just M104
(set-and-continue). Unlike the default case, Griffin does **not** emit a `T<N>`
tool-select command here -- that was already done earlier in `processStartingCode()`.

After this switch, the method proceeds to call `processInitialLayerBedTemperature()`
and `processInitialLayerExtrudersTemperatures()`, which are shared across all
flavors.

### 6.3 Nozzle Temperature Commands

**File:** `src/gcodeExport.cpp:1670-1744`
**Method:** `GCodeExport::writeTemperatureCommand()`

Griffin uses the same standard temperature GCode commands as Marlin:

- `M104 S<temp>` -- set temperature without waiting
- `M109 S<temp>` -- set temperature and wait
- `M104 S<temp> T<N>` -- set temperature for a specific extruder

There is no Griffin-specific branching in this method.

### 6.4 Bed Temperature Commands

**File:** `src/gcodeExport.cpp:1746-1774`
**Method:** `GCodeExport::writeBedTemperatureCommand()`

Griffin uses standard bed temperature commands:

- `M140 S<temp>` -- set bed temperature without waiting
- `M190 S<temp>` -- set bed temperature and wait

Only UltiGCode is excluded from bed temperature commands. Griffin is handled
normally here.

---

## 7. Prime Blob and Priming

Priming (the prime blob / "poop") is one of the most Griffin-specific features
in the codebase. Only Griffin and Cheetah support firmware-level priming via
the `G280` command.

### 7.1 `needPrimeBlob()`

**File:** `src/gcodeExport.cpp:905-916`

```cpp
bool GCodeExport::needPrimeBlob() const
{
    switch (getFlavor())
    {
    case EGCodeFlavor::GRIFFIN:
    case EGCodeFlavor::CHEETAH:
        return true;
    default:
        return false;
    }
}
```

This is the primary gate for all prime-blob-related logic. It returns `true`
**only** for Griffin and Cheetah.

### 7.2 `writePrimeTrain()`

**File:** `src/gcodeExport.cpp:1535-1588`

This method performs the full priming sequence:

1. **Skip if already primed**: If the current extruder has already been primed,
   return immediately.

2. **Move to prime position**: If `prime_blob_enable` is true, travel to the
   position specified by `extruder_prime_pos_x`, `extruder_prime_pos_y`, and
   `extruder_prime_pos_z`. The position can be absolute or relative, depending
   on `extruder_prime_pos_abs`.

3. **Emit G280** (Griffin/Cheetah only):

   ```cpp
   if (flavor_ == EGCodeFlavor::GRIFFIN || flavor_ == EGCodeFlavor::CHEETAH)
   {
       std::string command = "G280";
       if (! extruder_settings.get<bool>("prime_blob_enable"))
       {
           command += " S1";  // Disable prime blob
           should_correct_z = true;
       }
       *output_stream_ << command << new_line_;
   }
   ```

   - `G280` -- perform a full prime blob maneuver (extrudes material at the
     prime position)
   - `G280 S1` -- skip the actual blob but still update the material position
     in firmware

4. **Z-correction workaround** (`src/gcodeExport.cpp:1571-1580`):

   When `G280 S1` is used, a firmware bug causes incorrect Z positioning. The
   workaround emits an explicit `G0 Z<height>` command to correct this:

   ```cpp
   if (should_correct_z)
   {
       *output_stream_ << "G0 Z" << MMtoStream{ getPositionZ() } << new_line_;
   }
   ```

   The comment in the code explains this was a coordinated fix between CuraEngine
   and the firmware team: the `S1` strategy was only changing material position
   rather than being a "full maneuver minus the blob."

5. **Mark extruder as primed**: `extruder_attr_[current_extruder_].is_primed_ = true`

For non-Griffin flavors, the `else` branch is empty ("there is no prime gcode
for other firmware versions").

### 7.3 Prime Blob in FffGcodeWriter

**File:** `src/FffGcodeWriter.cpp:1327-1342`
**Method:** `FffGcodeWriter::getExtruderNeedPrimeBlobDuringFirstLayer()`

This method determines whether a specific extruder needs a prime blob on the
first layer. It checks two conditions:

1. `gcode.needPrimeBlob()` returns `true` (i.e., the flavor is Griffin/Cheetah)
2. The extruder is actually used AND `prime_blob_enable` is true for that
   extruder (checked via `storage.getExtruderPrimeBlobEnabled()`)

This affects:

- **Extruder scheduling** (`src/FffGcodeWriter.cpp:1604-1670`): Extruders
  requiring a prime blob are forced to be scheduled on the first print layer,
  even if they would otherwise not be used until later.
- **Brim start position** (`src/FffGcodeWriter.cpp:1365-1371`): When prime blob
  is enabled, the brim starts close to the prime position rather than the machine
  start position.
- **First travel move** (`src/FffGcodeWriter.cpp:154-157`): If prime blob is
  enabled, the first travel move is NOT set to the machine start position
  (because the prime blob position is used instead).

### 7.4 `getExtruderPrimeBlobEnabled()`

**File:** `src/sliceDataStorage.cpp:599+`

A helper that checks whether the `prime_blob_enable` setting is true for a given
extruder. Used by `getExtruderNeedPrimeBlobDuringFirstLayer()`.

---

## 8. Extruder Character and Extrusion Mode

### 8.1 Extruder Character

**File:** `src/gcodeExport.cpp:375-391`

Griffin uses the standard `'E'` character for extrusion values in GCode output.
This is shared with most flavors. Only `MACH3` differs by using `'A' + n`
(A, B, C, D for extruders 0-3).

```cpp
void GCodeExport::setFlavor(EGCodeFlavor flavor)
{
    this->flavor_ = flavor;
    if (flavor == EGCodeFlavor::MACH3)
    {
        for (int n = 0; n < MAX_EXTRUDERS; n++)
            extruder_attr_[n].extruder_character_ = 'A' + n;
    }
    else
    {
        for (int n = 0; n < MAX_EXTRUDERS; n++)
            extruder_attr_[n].extruder_character_ = 'E';
    }
}
```

### 8.2 Volumetric Mode

Griffin is **not** volumetric. E values represent mm of filament, not mm^3.
Only `ULTIGCODE` and `MARLIN_VOLUMATRIC` set `is_volumetric_ = true`.

```cpp
if (flavor == EGCodeFlavor::ULTIGCODE || flavor == EGCodeFlavor::MARLIN_VOLUMATRIC)
    is_volumetric_ = true;
else
    is_volumetric_ = false;
```

### 8.3 Per-Extruder E Values

As documented in the enum definition, Griffin stores E values separately per
extruder train. This is managed through the `ExtruderTrainAttributes` structure,
which tracks `retraction_e_amount_current_`, `current_e_value_`, and other
per-extruder state.

---

## 9. Retraction

Griffin uses standard G1-based retraction, the same as Marlin:

- **Retract**: `G1 F<speed> E<negative-value>`
- **Unretract**: `G1 F<speed> E<positive-value>`

This is in contrast to:
- `ULTIGCODE` and `MARLIN_VOLUMATRIC`, which use firmware retraction (`G10`/`G11`)
- `BFB`, which uses auto-retraction (`M227`)

The retraction handling code in `writeRetraction()` and `writeUnretractionAndPrime()`
does not have Griffin-specific branches -- it falls through to the default Marlin
behavior.

### 9.1 Startup Retraction Difference

The one retraction-related difference is in `processStartingCode()`:

- **Griffin**: Retracts after `writePrimeTrain()`, then skips the generic
  post-startup retraction block.
- **Other flavors**: Reset extrusion value to zero and then retract as the first
  move.

This ensures Griffin's retraction after priming is properly coordinated with the
G280 prime blob command.

---

## 10. Tool Changes

### 10.1 `startExtruder()`

**File:** `src/gcodeExport.cpp:1409-1476`

Griffin uses the standard `T<N>` tool change command, same as Marlin and most
other flavors. Only Makerbot differs by using `M135 T<N>`.

```cpp
if (flavor_ == EGCodeFlavor::MAKERBOT)
{
    *output_stream_ << "M135 T" << new_extruder << new_line_;
}
else
{
    *output_stream_ << "T" << new_extruder << new_line_;
}
```

The remainder of `startExtruder()` (executing extruder prestart/start code,
updating positions, resetting extrusion values) has no Griffin-specific logic.

### 10.2 `switchExtruder()`

**File:** `src/gcodeExport.cpp:1478-1521`

The extruder switch sequence (retract old extruder, execute end code, execute
start code, prime new extruder) contains no Griffin-specific branching. Griffin
uses the same retract + tool-change + prime flow as other flavors.

---

## 11. Jerk Control

**File:** `src/gcodeExport.cpp:1847-1877`
**Method:** `GCodeExport::writeJerk()`

This is the **only** place where Griffin and Cheetah produce different output.

```cpp
void GCodeExport::writeJerk(const Velocity& jerk)
{
    if (current_jerk_ != jerk)
    {
        switch (getFlavor())
        {
        case EGCodeFlavor::REPETIER:
            *output_stream_ << "M207 X" << jerk << new_line_;
            break;
        case EGCodeFlavor::REPRAP:
            *output_stream_ << "M566 X" << jerk * 60 << " Y" << jerk * 60 << new_line_;
            break;
        case EGCodeFlavor::CHEETAH:
            *output_stream_ << "M215 X" << jerk * 1000 << " Y" << jerk * 1000 << new_line_;
            break;
        default:  // Includes GRIFFIN
            *output_stream_ << "M205 X" << jerk << " Y" << jerk << new_line_;
            break;
        }

        if (getFlavor() == EGCodeFlavor::CHEETAH)
            estimate_calculator_.setMaxXyJerk(jerk / 200);
        else
            estimate_calculator_.setMaxXyJerk(jerk);
    }
}
```

| Flavor | Command | Unit | Time Estimate Factor |
|--------|---------|------|---------------------|
| Griffin | `M205 X<v> Y<v>` | mm/s (instantaneous speed change) | `jerk` |
| Cheetah | `M215 X<v> Y<v>` | mm/s^3 * 1000 (real jerk) | `jerk / 200` |

The Cheetah planner uses real jerk (rate of change of acceleration), which
fundamentally differs from Marlin's "jerk" (maximum instantaneous velocity
change). The factor of 1000 converts from internal units (m/s^3) to the firmware
unit, and the factor of 200 in the time estimate compensates for the different
physical interpretation.

---

## 12. Acceleration

**File:** `src/gcodeExport.cpp:1794-1845`
**Methods:** `writePrintAcceleration()`, `writeTravelAcceleration()`

Griffin falls through to the default (Marlin) case for acceleration:

```cpp
*output_stream_ << "M204 S" << PrecisionedDouble{ 0, acceleration } << new_line_;
```

Only `REPETIER` has a different acceleration command (`M201`). There is no
Griffin-specific acceleration handling.

For travel acceleration, Griffin again falls through to the default case, which
simply calls `writePrintAcceleration()` with the travel acceleration value.
Only `REPRAP` and `MARLIN` have special travel acceleration handling (`M204 T`).

---

## 13. Build Volume Temperature

**File:** `src/gcodeExport.cpp:1776-1792`
**Method:** `GCodeExport::writeBuildVolumeTemperatureCommand()`

```cpp
if (flavor_ == EGCodeFlavor::ULTIGCODE || flavor_ == EGCodeFlavor::GRIFFIN || flavor_ == EGCodeFlavor::CHEETAH)
{
    // Ultimaker printers don't support build volume temperature commands.
    return;
}
```

Griffin, Cheetah, and UltiGCode skip `M141`/`M191` build volume temperature
commands entirely. On Ultimaker printers, the build volume temperature is managed
by the firmware based on the header metadata (`;BUILD_VOLUME.TEMPERATURE:` field).

Note that the `BUILD_VOLUME.TEMPERATURE` header field IS written when
`machine_heated_build_volume` is true (see [Section 4](#4-file-header-generation)),
but no runtime GCode command is emitted.

---

## 14. Fan Control

**File:** `src/gcodeExport.cpp:1590-1665`
**Methods:** `writeFanCommand()`, `writeSpecificFanCommand()`

Griffin has no fan-control-specific logic. It falls through to the default
Marlin behavior:

- Fan on: `M106 S<0-255>`
- Fan off: `M107`

Only `MAKERBOT` has different fan commands (`M126`/`M127`).

---

## 15. Line Endings

**File:** `src/gcodeExport.cpp:119-126`

```cpp
if (flavor_ == EGCodeFlavor::BFB)
{
    new_line_ = "\r\n";
}
else
{
    new_line_ = "\n";
}
```

Griffin uses standard Unix line endings (`\n`). Only `BFB` uses Windows-style
line endings (`\r\n`).

---

## 16. Settings Reference

The following settings interact specifically with Griffin behavior:

### Primary Setting

| Setting | Type | Value | Description |
|---------|------|-------|-------------|
| `machine_gcode_flavor` | string | `"Griffin"` or `"Cheetah"` | Selects the GCode flavor |

### Priming Settings

| Setting | Type | Description |
|---------|------|-------------|
| `prime_blob_enable` | bool | Enables prime blob (G280 vs G280 S1) |
| `extruder_prime_pos_x` | coord_t | X position for prime blob |
| `extruder_prime_pos_y` | coord_t | Y position for prime blob |
| `extruder_prime_pos_z` | coord_t | Z position for prime blob |
| `extruder_prime_pos_abs` | bool | Whether prime position is absolute |

### Header Metadata Settings

| Setting | Type | Description |
|---------|------|-------------|
| `machine_heated_build_volume` | bool | Triggers BUILD_VOLUME.TEMPERATURE header |
| `build_volume_temperature` | Temperature | Build volume temperature value |
| `machine_nozzle_size` | double | Written to NOZZLE.DIAMETER header field |
| `machine_nozzle_id` | string | Written to NOZZLE.NAME header field |
| `material_diameter` | coord_t | Filament diameter for E calculation |

### PPR Settings (Print Process Reporting)

| Setting | Type | Description |
|---------|------|-------------|
| `ppr_enable` | bool | Enables PPR header fields |
| `flow_warn_limit` | double | Flow warning threshold |
| `flow_anomaly_limit` | double | Flow anomaly limit |
| `print_temp_warn_limit` | double | Printing temperature warning |
| `print_temp_anomaly_limit` | double | Printing temperature limit |
| `bv_temp_warn_limit` | double | Build volume temp warning |
| `bv_temp_anomaly_limit` | double | Build volume temp limit |

### Temperature Settings (used by all flavors, but with Griffin-specific behavior)

| Setting | Type | Description |
|---------|------|-------------|
| `material_print_temperature_layer_0` | Temperature | First-layer nozzle temperature |
| `material_print_temperature` | Temperature | Default nozzle temperature |
| `material_standby_temperature` | Temperature | Standby temperature for inactive extruders |
| `material_bed_temperature_layer_0` | Temperature | First-layer bed temperature |

---

## 17. Test Coverage

**File:** `tests/GCodeExportTest.cpp:191-306`

### `GriffinHeaderTest` (Parameterized)

The `GriffinHeaderTest` class (`tests/GCodeExportTest.cpp:191-232`) is a
parameterized test fixture that validates Griffin header generation with different
extruder counts.

**Test:** `HeaderGriffinFormat` (`tests/GCodeExportTest.cpp:234-304`)

This test:
1. Sets `flavor_` to `EGCodeFlavor::GRIFFIN`
2. Creates N extruder trains with `machine_nozzle_size=0.4` and
   `machine_nozzle_id=TestNozzle`
3. Calls `getFileHeader()` and parses the output line by line
4. Validates every header field in order

Verified fields:
- `;START_OF_HEADER`
- `;HEADER_VERSION:` (prefix only)
- `;FLAVOR:Griffin`
- `;GENERATOR.NAME:Cura_SteamEngine`
- `;GENERATOR.VERSION:<CURA_ENGINE_VERSION>`
- `;GENERATOR.BUILD_DATE:<date>`
- `;TARGET_MACHINE.NAME:<name>`
- Per-extruder: `.INITIAL_TEMPERATURE:`, `.NOZZLE.DIAMETER:0.4`, `.NOZZLE.NAME:TestNozzle`
- `;BUILD_PLATE.INITIAL_TEMPERATURE:`
- `;PRINT.GROUPS:0`
- `;PRINT.SIZE.MIN/MAX.X/Y/Z:`
- `;SLICE_UUID:`
- `;END_OF_HEADER`

**Parameterization** (`tests/GCodeExportTest.cpp:306`):

```cpp
INSTANTIATE_TEST_SUITE_P(GriffinHeaderTestInstantiation, GriffinHeaderTest, testing::Values(0, 1, 2, 9));
```

The test runs with 0, 1, 2, and 9 extruders.

### Stress Benchmark Settings

Several stress benchmark configurations use Griffin flavor:

- `stress_benchmark/resources/001.settings`
- `stress_benchmark/resources/008.settings`
- `stress_benchmark/resources/009.settings`
- `stress_benchmark/resources/010.settings`
- `stress_benchmark/resources/012.settings`
- `stress_benchmark/resources/021.settings`
- `stress_benchmark/resources/026.settings`
- `stress_benchmark/resources/027.settings`
- `stress_benchmark/resources/030.settings`
- `stress_benchmark/resources/043.settings`
- `stress_benchmark/resources/044.settings`
- `stress_benchmark/resources/065.settings`
- `stress_benchmark/resources/066.settings`

These use `machine_gcode_flavor=Griffin` and exercise Griffin behavior in
integration-level tests.

---

## 18. Source File Reference

| File | Lines | Content |
|------|-------|---------|
| `include/settings/EnumSettings.h` | 152-230 | `EGCodeFlavor` enum with `GRIFFIN = 6` and `CHEETAH = 61` |
| `src/settings/Settings.cpp` | 373-400 | String-to-enum parsing (`"Griffin"` -> `GRIFFIN`) |
| `include/gcodeExport.h` | 269 | `getFlavor()` declaration |
| `include/gcodeExport.h` | 423 | `needPrimeBlob()` declaration |
| `src/gcodeExport.cpp` | 85 | `preSetup()`: reads `machine_gcode_flavor` setting |
| `src/gcodeExport.cpp` | 119-126 | Line ending selection (Griffin uses `\n`) |
| `src/gcodeExport.cpp` | 168-175 | `setInitialTemp()`: pre-sets current temperature |
| `src/gcodeExport.cpp` | 177-202 | `flavorToString()`: returns `"Griffin"` or `"Cheetah"` |
| `src/gcodeExport.cpp` | 205-295 | `getFileHeader()`: structured Griffin header |
| `src/gcodeExport.cpp` | 375-399 | `setFlavor()`: extruder character and volumetric mode |
| `src/gcodeExport.cpp` | 695-780 | `processStartingCode()`: Griffin startup sequence |
| `src/gcodeExport.cpp` | 870-903 | `processInitialLayerTemperature()`: wait for start extruder |
| `src/gcodeExport.cpp` | 905-916 | `needPrimeBlob()`: returns true for Griffin/Cheetah |
| `src/gcodeExport.cpp` | 1535-1588 | `writePrimeTrain()`: G280 priming command |
| `src/gcodeExport.cpp` | 1776-1792 | `writeBuildVolumeTemperatureCommand()`: skipped for Griffin |
| `src/gcodeExport.cpp` | 1794-1845 | `writePrintAcceleration()` / `writeTravelAcceleration()`: default (M204) |
| `src/gcodeExport.cpp` | 1847-1877 | `writeJerk()`: Griffin uses M205, Cheetah uses M215 |
| `src/FffGcodeWriter.cpp` | 154-157 | First travel move skipped if prime blob enabled |
| `src/FffGcodeWriter.cpp` | 1327-1342 | `getExtruderNeedPrimeBlobDuringFirstLayer()` |
| `src/FffGcodeWriter.cpp` | 1365-1371 | Brim start position near prime position |
| `src/FffGcodeWriter.cpp` | 1604-1670 | Extruder scheduling on first layer for prime blob |
| `src/FffGcodeWriter.cpp` | 4282-4289 | Travel to prime position before extruder switch |
| `src/sliceDataStorage.cpp` | 599+ | `getExtruderPrimeBlobEnabled()` |
| `include/FffGcodeWriter.h` | 252 | `getExtruderNeedPrimeBlobDuringFirstLayer()` declaration |
| `include/sliceDataStorage.h` | 454 | `getExtruderPrimeBlobEnabled()` declaration |
| `tests/GCodeExportTest.cpp` | 191-306 | `GriffinHeaderTest` parameterized test |

---

## 19. Behavioral Comparison with Other Flavors

This table summarizes how Griffin differs from each other flavor in key areas.
A dash (--) means the behavior is the same as Griffin.

| Behavior | Griffin | Cheetah | Marlin | UltiGCode | Makerbot | BFB | MACH3 | RepRap | Repetier |
|----------|---------|---------|--------|-----------|----------|-----|-------|--------|----------|
| Header format | Structured (`;START_OF_HEADER`...`;END_OF_HEADER`) | -- | Simple `;FLAVOR:` / `;TIME:` | Simple + `;MATERIAL:` | Simple | Simple | Simple | Simple | Simple |
| Extrusion unit | mm | -- | mm | mm^3 | mm | RPM | mm | mm^3 | mm |
| Extruder character | E | -- | E | E | E | E | A/B/C/D | E | E |
| Retraction | G1 E | -- | G1 E | G10/G11 | G1 E | M227 auto | G1 E | G10/G11 | G1 E |
| Tool change | T\<N\> | -- | T\<N\> | T\<N\> | M135 T\<N\> | T\<N\> | T\<N\> | T\<N\> | T\<N\> |
| Jerk command | M205 | M215 (m/s^3) | M205 | M205 | M205 | M205 | M205 | M566 | M207 |
| Accel command | M204 S | -- | M204 S | M204 S | M204 S | M204 S | M204 S | M204 S | M201 |
| Fan on/off | M106/M107 | -- | M106/M107 | M106/M107 | M126/M127 | M106/M107 | M106/M107 | M106/M107 | M106/M107 |
| Prime command | G280 | -- | None | None | None | None | None | None | None |
| Line ending | `\n` | -- | `\n` | `\n` | `\n` | `\r\n` | `\n` | `\n` | `\n` |
| Build vol temp | Skipped (header only) | -- | M141/M191 | Skipped | M141/M191 | M141/M191 | M141/M191 | M141/M191 | M141/M191 |
| Initial temp tracking | Pre-set | -- | Not pre-set | Pre-set | Not pre-set | Not pre-set | Not pre-set | Not pre-set | Not pre-set |
| Wait for start extruder | Always | -- | Conditional | Never | Conditional | Conditional | Conditional | Conditional | Conditional |
| Startup tool select | Before start gcode | -- | In `processInitialLayerTemperature` | Skipped | In `processInitialLayerTemperature` | In `processInitialLayerTemperature` | In `processInitialLayerTemperature` | In `processInitialLayerTemperature` | In `processInitialLayerTemperature` |

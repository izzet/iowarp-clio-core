# IOWarp ADIOS2 Adapter

## Overview
This adapter provides integration between IOWarp's Context Transfer Engine (CTE) and ADIOS2 through a plugin engine interface.

## Status
The adapter builds and writes with ADIOS2 2.11.0 (tested with C++ and Python writers). The `Variable<T>()` header
syntax issue of some ADIOS2 versions under C++20 is avoided by building the engine as C++17 (see `CMakeLists.txt`).

## Build Configuration

### CMake Options
- `CLIO_CTE_ENABLE_ADIOS2_ADAPTER`: Enable/disable ADIOS2 adapter (default: OFF)
- The adapter does NOT require ELF support (it's a plugin, not an interceptor)

### Dependencies
- ADIOS2 (required)
- MPI (optional - adapter will build without MPI support if not available)
- IOWarp CTE core client library

### Building
```bash
cmake --preset=debug -DCLIO_CTE_ENABLE_ADIOS2_ADAPTER=ON
make iowarp_engine
```

## Usage

Writer, via an ADIOS2 XML config:
```xml
<io name="SimulationOutput">
  <engine type="Plugin">
    <parameter key="PluginName" value="iowarp"/>
    <parameter key="PluginLibrary" value="iowarp_engine"/>
    <parameter key="Tag" value="gs.bp"/>   <!-- optional CTE tag name; default: the engine name -->
  </engine>
</io>
```
- Set `ADIOS2_PLUGIN_PATH` to the directory holding `libiowarp_engine.so` (e.g. `<prefix>/lib`).
- The CLIO runtime must be running, and the client must find the same config (`CLIO_CLIENT_CONF`).
- Each `Put` of a variable in step `n` (1-based) on rank `r` becomes blob `<var>_step_<n>_rank_<r>` in the tag.

## Known Limitations

- **No variable metadata is stored.** `InquireVariable` returns no variable, so readers must `DefineVariable`
  themselves with the writer's shape and count.
- **Reads are per rank and whole-blob.** A `Get` on rank `r` reads blob `<var>_step_<n>_rank_<r>` from offset 0
  with size `prod(count) * sizeof(T)`. The selection's start is not used. A reader therefore needs the writer's
  rank count and per-rank counts; other decompositions need their own redistribution.
- **Steps advance by `BeginStep`.** Call `BeginStep` once per written step to reach a given step. ADIOS2's
  `Plugin` engine does not forward `CurrentStep`, which throws "Engine Plugin does not support CurrentStep";
  readers that rely on it (e.g. iowarp-gray-scott's `pdf_calc`) do not run unchanged.

## Implementation Details

### API Updates
The adapter has been updated to work with the current CTE API:
- Removed `mctx` (MemoryCtx) parameters - no longer used in CTE API
- Updated to use `CLIO_CTE_CLIENT` global singleton
- Fixed buffer allocation to use `AllocateBuffer()` instead of template version
- Updated constructor to use move semantics for `adios2::helper::Comm`

### Key Features
- Async and sync Put/Get operations
- Tag-based blob organization (ADIOS file = CTE tag)
- Step-based data management
- Shared memory buffer handling for efficient data transfer

## Architecture

The adapter creates a bridge between ADIOS2's plugin engine interface and IOWarp's CTE:

1. **ADIOS2 File → CTE Tag**: Each ADIOS2 file/session maps to a CTE tag
   - The tag name is the engine parameter `Tag` if set, otherwise the engine name. Through ADIOS2's
     `Plugin` engine the engine name is the plugin name, so set `Tag` (e.g. to the output file name) to keep
     the blobs of different files or runs apart:
     `io.SetParameters({{"PluginName", "iowarp"}, {"PluginLibrary", "iowarp_engine"}, {"Tag", "gs.bp"}});`
2. **ADIOS2 Variable → CTE Blob**: Each variable write becomes a blob in CTE
3. **Step Management**: ADIOS2 steps are encoded in blob names

## Future Work
- Test with a working ADIOS2 installation
- Add comprehensive unit tests
- Optimize async operations with proper Future tracking
- Add performance benchmarks

## Contact
For issues or questions, please contact the IOWarp development team.

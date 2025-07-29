# Report #2 - Date: 2025-07-25

## Milestone Status for Report #2

The following paragraphs summarize the status of each milestone at the time of this report.

### ✅ 1b. Decouple I/O features (excluding HDF5)

The I/O plugin system has been successfully migrated to `sigima_`, allowing for flexible I/O operations.

### ✅ 1c. Redesign the API for the new core library

The API redesign is complete. The new object model for signals and images is fully independent from the `cdl` module which has been renamed to `datalab` (whereas the `cdl` Python package has been renamed to `datalab-platform` on PyPI but no release has been made yet).

The following actions have been completed:

- Removed all dependencies on `cdl`
- Removed all references to `Conf`:
  - Replaced `Conf` with a new option system (`options` singleton defined in `sigima/config.py`)
  - Contrary to DataLab's `Conf` which is a configuration management system based on a INI file serialization, this new option system is an in-memory configuration system that allows for dynamic updates and is not serialized to disk, which is more suitable for the new core library.
  - DataLab's `Conf` is now synchronized with Sigima's `options` system, allowing for a unified configuration management approach.
- NumPy version was bumped to 1.22.0, due to vulnerabilities.
- Clarified the role of the `PREFIX` attribute in `BaseObj`

## Code References for Report #2

- [`feature/sigima_options` branch](https://github.com/DataLab-Platform/DataLab/tree/feature/sigima_options) – development branch
- DataLab commits related to this report:
  - [First DataLab commit](https://github.com/DataLab-Platform/DataLab/commit/428e281c41338e7e70032f14524fbfa1341c84a9)
  - [Last DataLab commit](https://github.com/DataLab-Platform/DataLab/commit/93bdb7fdef2563d0a3434a291a4cae6156da024d)
- Sigima commits related to this report:
  - [First Sigima commit](https://github.com/DataLab-Platform/Sigima/commit/c15584fd6cc49b2dbba6530e48522dea0cbd26f7)
  - [Last Sigima commit](https://github.com/DataLab-Platform/Sigima/commit/c61a7e680e5533c8733d002efa8593db4bcec7ab)
  
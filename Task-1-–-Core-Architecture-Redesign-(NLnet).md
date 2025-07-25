# Task 1 – Core Architecture Redesign (NLnet)

This page documents the results of Task 1 of the NLnet-funded DataLab refactoring project.

## Summary

This task focused on decoupling the computation engine, object model, and I/O layer from the existing DataLab application (`cdl` module), in order to prepare a standalone processing library.

## Report #1 - Date: 2025-06-26

> ℹ️ Since the date of this report, the `sigima_` module has been renamed to `sigima`, and has been externalized into a standalone package named [Sigima](https://github.com/DataLab-Platform/Sigima). Other changes have also been made to the DataLab codebase, but this report will not cover those changes.

### Milestone Status for Report #1

The following paragraphs summarize the status of each milestone at the time of this report.

#### ✅ 1a. Decouple core data model and computational functions

All core signal/image processing features have been migrated from the `cdl` module to a new internal module named `sigima_`, which is fully independent from GUI-related logic.

Achieving this milestone involved a specification and design phase that started in early May 2025, followed by a development phase that began in late May 2025. The development phase was completed on June 26, 2025, with the merge of the `feature/sigima` branch into the `develop` branch (branch `feature/sigima` has been deleted since then).

The work behind this task involved the following commits:

- Commit e383b71: First commit, initial creation of `sigima_` module (which was initially named `sigima` but later renamed to `sigima_` to avoid conflicts with the future standalone package).
- Commit d59f7ea: Last commit, marking the completion of the core migration.

#### 🟡 1b. Decouple I/O features (excluding HDF5)

Basic I/O functions have been successfully extracted to `sigima_`, but the I/O plugin system from `cdl.plugins` is still pending migration.

➡️ Remaining action:

- Implement a flexible I/O plugin architecture within `sigima_`, similar to the one in `cdl`.

#### 🚧 1c. Redesign the API for the new core library

The API redesign is underway. A new object model for signals and images is in place, but still relies on some shared infrastructure from the `cdl` package.

➡️ Remaining actions (as listed in `sigima_/__init__.py`):

- Remove all dependencies on `cdl`
- Remove all references to `Conf` (if no longer needed)
- Evaluate setting a minimum NumPy version to enable advanced type hints
- Clarify the role of the `PREFIX` attribute in `BaseObj`

#### ✅ 1d. Refactor the application layer to integrate the new core

The `cdl` package has been updated to use `sigima_` as its processing backend.  
All previously embedded logic in `cdl` now delegates to `sigima_`.

The work behind this task has been done together with the work on milestone 1a, and is reflected in the same commits.

> 💡 Even though this milestone was initially planned to be completed after the core migration, it was more efficient to implement it in parallel.

### Code References for Report #1

- [`feature/sigima` branch](https://github.com/DataLab-Platform/DataLab/tree/feature/sigima) – development branch
- [Merge commit](https://github.com/DataLab-Platform/DataLab/commit/bf2894fbd76e70970ce0ed9e92ec876e9945b3ca)
- [`develop` branch](https://github.com/DataLab-Platform/DataLab/tree/develop) – merged result
- Migration tracked in [`sigima_/__init__.py`](https://github.com/DataLab-Platform/DataLab/blob/d59f7ea440f2304f17b0846d3ed8ab1964b3d5f5/sigima_/__init__.py)

### Next steps after Report #1

- Extract `sigima_` into a standalone `sigima` package
- Rename `cdl` to `datalab`, and `cdl` package to `datalab-platform`
- Move tests and documentation
- Implement plugin systems in `sigima`

## Report #2 - Date: 2025-07-25

### Milestone Status for Report #2

The following paragraphs summarize the status of each milestone at the time of this report.

#### ✅ 1b. Decouple I/O features (excluding HDF5)

The I/O plugin system has been successfully migrated to `sigima_`, allowing for flexible I/O operations.

#### ✅ 1c. Redesign the API for the new core library

The API redesign is complete. The new object model for signals and images is fully independent from the `cdl` module which has been renamed to `datalab` (whereas the `cdl` Python package has been renamed to `datalab-platform` on PyPI but no release has been made yet).

The following actions have been completed:

- Removed all dependencies on `cdl`
- Removed all references to `Conf`:
  - Replaced `Conf` with a new option system (`options` singleton defined in `sigima/config.py`)
  - Contrary to DataLab's `Conf` which is a configuration management system based on a INI file serialization, this new option system is an in-memory configuration system that allows for dynamic updates and is not serialized to disk, which is more suitable for the new core library.
  - DataLab's `Conf` is now synchronized with Sigima's `options` system, allowing for a unified configuration management approach.
- NumPy version was bumped to 1.22.0, due to vulnerabilities.
- Clarified the role of the `PREFIX` attribute in `BaseObj`

### Code References for Report #2

- [`feature/sigima_options` branch](https://github.com/DataLab-Platform/DataLab/tree/feature/sigima_options) – development branch
- DataLab commits related to this report:
  - [First DataLab commit](https://github.com/DataLab-Platform/DataLab/commit/428e281c41338e7e70032f14524fbfa1341c84a9)
  - [Last DataLab commit](https://github.com/DataLab-Platform/DataLab/commit/93bdb7fdef2563d0a3434a291a4cae6156da024d)
- Sigima commits related to this report:
  - [First Sigima commit](https://github.com/DataLab-Platform/Sigima/commit/c15584fd6cc49b2dbba6530e48522dea0cbd26f7)
  - [Last Sigima commit](https://github.com/DataLab-Platform/Sigima/commit/c61a7e680e5533c8733d002efa8593db4bcec7ab)
  
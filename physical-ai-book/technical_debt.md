# Technical Debt

- **Item**: `pybullet` installation
- **Date**: 2025-12-07
- **Issue**: The `pybullet` library failed to install because it requires Microsoft C++ Build Tools to be compiled from source on Windows.
- **Workaround**: `pybullet` was temporarily removed from `requirements.txt` to allow other dependencies to be installed.
- **Resolution**: To use `pybullet`, the "Microsoft C++ Build Tools" must be installed, or a pre-compiled wheel for the current Python and system architecture must be found. For now, development will proceed without it.

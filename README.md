# system-crypto-fabric

A unified library handling hardware drivers, optimized data processing, and secure cryptographic interface operations within embedded systems.

## Overview

`system-crypto-fabric` is a foundational software library designed to provide a unified and secure abstraction layer for interfacing hardware, managing data processing optimizations, and executing cryptographic operations on resource-constrained embedded systems. It consolidates complex hardware drivers, low-level system utilities, and optimized mathematical routines into a cohesive package.

## Features

*   **Hardware Abstraction Layer (HAL):** Provides unified interfaces for various embedded system controllers through dedicated hardware driver modules (`wmbus_drivers.c`, `ctrl2080rc_h`, `hu_lib.c`, etc.).
*   **Secure Cryptographic Interface:** Implements standardized functions for handling cryptographic operations, ensuring secure data exchange within the system.
*   **Optimized Data Processing:** Includes specialized algorithms and data type handling routines (`softfloat_i64_to_f32.c`, `adam.c`) designed for performance enhancement in restricted environments.
*   **System Management Utilities:** Offers functions for managing system context, interrupt services, logging, and configuration utilities.

## Architecture Details

The repository structure reflects a modular architecture, carefully organized to separate core operational logic, cryptographic handling, communication drivers, and utility functions.

### Key Modules:

*   **Drivers & Bus Management:** Modules dedicated to interacting with various hardware entities and buses.
*   **Cryptographic Services:** Components responsible for secure calculations and interface operations.
*   **Data & Algorithm Processing:** Optimized implementations for mathematical transformations and system data exchange.
*   **Kernel Utilities:** Low-level system integration methods for logging, interrupt servicing, and system configuration.

## Setup and Installation

This project requires careful compilation as it deals with system-level embedded concerns.

### Prerequisites

*   A C/C++ compiler (e.g., GCC).
*   Cargo (for managing dependencies if applicable).
*   Docker (if running environment/testing tools need containerization).

### Building the Project

The system relies on structured compilation across its multiple modules. Compilation involves cross-referencing data between hardware interfaces, cryptographic routines, and utility layer definitions. Compilation and environment readiness are managed through the build process defined (implicitly via configurations like `rules_manifest.toml` and `Cargo.toml`).

To build the library and testing structures, utilize the standard build workflow as defined by the project environment configurations.

### Source Files

The project includes modular source files defining the various components:

*   `src/build_common_common.h`
*   `src/game_data.c`
*   `src/res_toby4.h`
*   `src/tpm_test_keys.c`
*   `src/ctrl2080rc_h`
*   `src/doomcom.c`
*   `src/ax_check_library.c`
*   `src/softfloat_i64_to_f32.c`
*   `src/confidential_compute_api.h`
*   `src/kernel_mig_manager.c`
*   `src/hu_lib.c`
*   `src/adam.c`
*   `src/rmconfig_util.h`
*   `src/g_intr_service_nvoc.h`
*   `src/slowpath_dispatch.c`
*   `src/hulib.h`
*   `src/libos_log.c`
*   `src/wmbus_drivers.c`
*   `src/m_system.c`
*   `src/crypto_compat.h`
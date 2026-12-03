
# CoPhree: A Modular Pythonic Framework for the Integrative Simulation of Multiphysics and Geochemical Processes

## 1. Introduction

CoPhree is a Python-driven framework for the sequential coupling of COMSOL Multiphysics and PHREEQC. It coordinates physical transport simulations in COMSOL and geochemical calculations in PHREEQC through Python.

The framework uses the Python `mph` package to communicate directly with COMSOL, avoiding the MATLAB/LiveLink intermediary used in the previous CPqPy implementation. Python manages the execution of the two simulation programs and the exchange of data between them.

CoPhree currently provides two benchmark applications:

- **Case 1:** Multicomponent cation exchange.
- **Case 2:** Pesticide transport and transformation in porous media.

The source code of CoPhree is publicly available under the MIT License. However, running the complete workflow requires a valid commercial COMSOL Multiphysics license, as well as the required Python environment and PHREEQC installation.

## 2. Main Features

- **Python-driven workflow:** Python coordinates the execution of COMSOL and PHREEQC.
- **Direct COMSOL communication:** The `mph` package provides the Python interface to COMSOL without requiring MATLAB/LiveLink as an intermediary.
- **Sequential coupling:** COMSOL and PHREEQC perform their respective calculations sequentially at each coupling time step.
- **Bidirectional data exchange:** Simulation data are transferred between the two programs through intermediate text files.
- **Benchmark applications:** Two example cases are provided to demonstrate the coupling workflow under different simulation conditions.

## 3. Coupling Procedure

CoPhree coordinates COMSOL and PHREEQC through a sequential, non-iterative data exchange procedure.

The general workflow is as follows:

1. COMSOL performs the initial physical simulation and exports the relevant results.
2. Python reads and processes the COMSOL output data and transfers the required information to PHREEQC.
3. PHREEQC performs the geochemical calculations using the provided input data and geochemical database.
4. Python retrieves the PHREEQC results and prepares the data for transfer back to COMSOL.
5. COMSOL reads the updated data and performs the subsequent physical simulation.
6. The data exchange procedure continues until the prescribed simulation period is completed.

The coupling procedure is sequential. No additional iterative exchange between COMSOL and PHREEQC is performed within an individual coupling time step.

## 4. Repository Structure

The repository is organized as follows:

```text
CoPhree/
│
├── Case1/
│   ├── Results/
│   ├── Case1_first.mph
│   ├── Case1_second.mph
│   ├── Main.py
│   ├── main_1.py
│   ├── comsol_1.py
│   ├── comsol_2.py
│   ├── phreeqc_1.py
│   ├── phreeqc_2.py
│   └── phreeqc.dat
│
├── Case2/
│   ├── Results/
│   ├── Main.py
│   ├── main_1.py
│   ├── comsol_1.py
│   ├── comsol_2.py
│   ├── phreeqc_1.py
│   ├── phreeqc_2.py
│   ├── pesti_initial_new.mph
│   ├── pesti_new.mph
│   └── pesti.dat
│
├── LICENSE
├── README.md
├── USER_GUIDE.md
└── requirements.txt
```

### Directory descriptions

| Directory/File | Description |
|---|---|
| `Case1/` | Files required for the multicomponent cation exchange application. |
| `Case2/` | Files required for the pesticide transport and transformation application. |
| `Results/` | Stores the COMSOL input and output files used for data exchange in the corresponding case. |
| `*.mph` | COMSOL Multiphysics model files. |
| `*.dat` | PHREEQC geochemical database files used in the corresponding case. |
| `Main.py` | Entry point for running the corresponding case. |
| `main_1.py` | Handles the initial calculation workflow. |
| `comsol_1.py` | Handles the initial COMSOL calculation. |
| `phreeqc_1.py` | Handles the initial PHREEQC calculation. |
| `comsol_2.py` | Handles subsequent COMSOL calculations. |
| `phreeqc_2.py` | Handles subsequent PHREEQC calculations. |
| `requirements.txt` | Lists the required third-party Python packages. |
| `USER_GUIDE.md` | Provides additional instructions for using CoPhree. |

Each case has its own COMSOL models, PHREEQC database, and `Results` directory. The two cases should be configured and run independently.

## 5. Software Requirements

The following environment was used for the current implementation and testing of CoPhree.

| Component | Version / Requirement |
|---|---|
| Operating system | Windows 10 / Windows 11 |
| Python | 3.10 |
| COMSOL Multiphysics | 6.0 |
| PHREEQC | 3.7.3 |
| NumPy | 2.2.6 |
| mph | 1.3.0 |
| phreeqc (Python package) | 0.2.1 |

**Important notes:**

- A valid commercial COMSOL Multiphysics license is required to run the COMSOL models.
- COMSOL must be properly installed and configured for communication through the Python `mph` package.
- PHREEQC must be available in the required Python environment.
- The listed operating systems and software versions describe the tested environment. Compatibility with other operating systems or software versions has not been established.

## 6. Installation and Configuration

### 6.1 Clone the repository

Download the repository using Git:

```bash
git clone https://github.com/yakiwei/CoPhree.git
```

Alternatively, download the repository as a ZIP archive from GitHub and extract it to a local directory.

### 6.2 Install Python dependencies

Open a terminal in the root directory of the downloaded repository and install the required Python packages:

```bash
pip install -r requirements.txt
```

### 6.3 Configure COMSOL file paths

**This step is required before running either case.**

The COMSOL models use explicitly specified file paths for input and output operations. These paths are hard-coded in the COMSOL models.

After downloading the repository, users must manually update the relevant file paths in each COMSOL model to match the location of their local CoPhree directory.

The paths must point to the corresponding `Results` directory:

- **Case 1:** `Case1/Results/`
- **Case 2:** `Case2/Results/`

Make sure that the input and output file paths configured in the COMSOL models are correct before running the corresponding case.

The Python scripts use paths configured for the repository structure. Therefore, keep the original directory organization when running the examples.

## 7. Running the Examples

Each case is executed independently through its own `Main.py` file.

### 7.1 Case 1: Multicomponent Cation Exchange

Navigate to the Case1 directory:

```bash
cd CoPhree/Case1
```

Run the main script:

```bash
python Main.py
```

This case demonstrates the sequential exchange of data between COMSOL and PHREEQC for a multicomponent cation exchange simulation.

The PHREEQC database used in this case is:

```text
phreeqc.dat
```

### 7.2 Case 2: Pesticide Transport and Transformation

Navigate to the Case2 directory:

```bash
cd CoPhree/Case2
```

Run the main script:

```bash
python Main.py
```

This case demonstrates the sequential coupling of physical transport and geochemical calculations for pesticide transport and transformation in porous media.

The PHREEQC database used in this case is:

```text
pesti.dat
```

**Note:** Before executing either case, ensure that the COMSOL file paths have been configured correctly and that the required COMSOL and PHREEQC environments are available.

## 8. Input and Output Files

### 8.1 Input files

The main input files are provided in the corresponding case directories.

| Case | COMSOL models | PHREEQC database |
|---|---|---|
| Case 1 | `Case1_first.mph`, `Case1_second.mph` | `phreeqc.dat` |
| Case 2 | `pesti_initial_new.mph`, `pesti_new.mph` | `pesti.dat` |

Users should use the supplied COMSOL models and PHREEQC databases for the corresponding benchmark applications.

### 8.2 Results directory

Each case contains an independent `Results` directory:

```text
Case1/Results/
Case2/Results/
```

These directories are used to store the COMSOL input and output files involved in the data exchange between COMSOL and PHREEQC.

The files are used during the simulation workflow to transfer data between the two programs. Their contents are updated as the calculations proceed.

Users should ensure that the corresponding `Results` directory exists and that the paths configured in the COMSOL models point to the correct directory.

## 9. Notes on Reproducibility

To reproduce the two benchmark applications:

1. Download the CoPhree repository.
2. Install the required Python packages.
3. Install and configure COMSOL Multiphysics and PHREEQC.
4. Manually update the hard-coded file paths in the COMSOL models to match the local repository location.
5. Preserve the directory structure of the repository.
6. Run `Main.py` in the corresponding case directory.

The results may depend on the software versions, model settings, input files, and computing environment. For reproducibility, users should use the supplied model files and databases and document any changes made to the original configuration.

## 10. Limitations

The current implementation of CoPhree has several limitations:

- **Software dependency:** Running the complete workflow requires a valid commercial COMSOL Multiphysics license.
- **Platform compatibility:** The current implementation has been tested in Windows environments. Compatibility with Linux, macOS, and cluster environments has not been tested.
- **Sequential coupling:** COMSOL and PHREEQC exchange data sequentially. No iterative coupling procedure is implemented within an individual coupling time step.
- **File-based data exchange:** Intermediate text files are used for communication between COMSOL and PHREEQC. This approach introduces file input/output operations during the simulation.
- **Benchmark scope:** The current repository provides two benchmark applications. Further evaluation is required before drawing conclusions about performance in other application scenarios.

## 11. License

The CoPhree source code is distributed under the MIT License. See the `LICENSE` file for details.

COMSOL Multiphysics and PHREEQC are third-party software. Their use is subject to their respective licenses and terms of use. The MIT License applies to the CoPhree source code and does not grant rights to use COMSOL Multiphysics or other third-party software.

## 12. User Guide

For additional instructions on the repository structure, configuration, and execution of the example cases, please refer to:

[`USER_GUIDE.md`](USER_GUIDE.md)

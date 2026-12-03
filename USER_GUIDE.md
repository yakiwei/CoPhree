
# CoPhree User Guide

## 1. Overview

CoPhree is a Python-driven framework for coordinating COMSOL Multiphysics and PHREEQC through sequential data exchange. This repository provides two benchmark cases to demonstrate its use:

- **Case 1:** Multicomponent cation exchange.
- **Case 2:** Pesticide transport and transformation in porous media.

Each case contains its own COMSOL models, PHREEQC database, Python scripts, and `Results` directory. The two cases can be run independently.

This guide describes the repository structure, software requirements, path configuration, and procedures for running the benchmark cases.

## 2. Repository Structure

The repository is organized as follows:

```text
CoPhree/
├── Case1/
│   ├── Results/
│   ├── Case1_first.mph
│   ├── Case1_second.mph
│   ├── Main.py
│   ├── comsol_1.py
│   ├── comsol_2.py
│   ├── main_1.py
│   ├── phreeqc.dat
│   ├── phreeqc_1.py
│   └── phreeqc_2.py
│
├── Case2/
│   ├── Results/
│   ├── .gitkeep
│   ├── Main.py
│   ├── comsol_1.py
│   ├── comsol_2.py
│   ├── main_1.py
│   ├── pesti.dat
│   ├── pesti_initial_new.mph
│   ├── pesti_new.mph
│   ├── phreeqc_1.py
│   └── phreeqc_2.py
│
├── LICENSE
├── README.md
├── USER_GUIDE.md
└── requirements.txt
```

The main Python scripts have the following roles:

| File | Description |
|---|---|
| `Main.py` | Main entry point that sequentially executes `main_1.py`, `comsol_2.py`, and `phreeqc_2.py`. |
| `main_1.py` | Coordinates the initial calculation by calling `comsol_1.py` and `phreeqc_1.py`. |
| `comsol_1.py` | Performs the initial COMSOL calculation. |
| `phreeqc_1.py` | Performs the initial PHREEQC calculation. |
| `comsol_2.py` | Performs subsequent COMSOL calculations. |
| `phreeqc_2.py` | Performs subsequent PHREEQC calculations. |

The execution procedure is:

1. `Main.py` starts `main_1.py`.
2. `main_1.py` calls `comsol_1.py` and `phreeqc_1.py` to perform the initial calculations.
3. After `main_1.py` finishes, `Main.py` proceeds to execute `comsol_2.py`.
4. After `comsol_2.py` finishes, `Main.py` executes `phreeqc_2.py`.

The three scripts launched by `Main.py` are executed sequentially, not in parallel.

## 3. Software Requirements and Configuration

### 3.1 Tested Environment

The framework has been tested under the following software environment:

| Component | Version |
|---|---|
| Operating system | Windows 10 / Windows 11 |
| Python | 3.10 |
| COMSOL Multiphysics | 6.0 |
| PHREEQC | 3.7.3 |
| NumPy | 2.2.6 |
| mph | 1.3.0 |
| phreeqc (Python package) | 0.2.1 |

A valid commercial COMSOL Multiphysics license is required. PHREEQC and the corresponding Python interface must also be available in the execution environment.

The listed operating systems and software versions represent the tested configuration. Compatibility with other operating systems or software versions has not been verified.

### 3.2 Install Python Dependencies

Open a terminal in the root directory of the CoPhree repository and install the required Python packages:

```bash
pip install -r requirements.txt
```

The `requirements.txt` file specifies the third-party Python packages required by the framework.

### 3.3 Configure COMSOL File Paths

The COMSOL models use file paths to read and write data exchanged between COMSOL and PHREEQC.

These file paths are configured inside the COMSOL model files. Because the paths are hard-coded, users must manually check and update them in the corresponding COMSOL models to match the local location of the CoPhree repository.

The paths must point to the `Results` directory belonging to the relevant case:

- Case 1: `Case1/Results/`
- Case 2: `Case2/Results/`

For example, when running Case 1, the COMSOL models `Case1_first.mph` and `Case1_second.mph` must use the appropriate file paths under `Case1/Results/`.

Similarly, when running Case 2, the models `pesti_initial_new.mph` and `pesti_new.mph` must use the appropriate file paths under `Case2/Results/`.

The Python scripts use paths based on the repository directory structure. Users should retain the original organization of the case directories and avoid moving individual scripts or model files to other locations.

## 4. Running the Benchmark Cases

Each benchmark case is run independently through its own `Main.py` file.

### 4.1 Case 1: Multicomponent Cation Exchange

The required files are located in the `Case1` directory:

- `Case1_first.mph`
- `Case1_second.mph`
- `phreeqc.dat`
- Python scripts in the same directory

After completing the COMSOL path configuration, open a terminal in the directory containing the `CoPhree` folder and execute:

```bash
cd CoPhree/Case1
python Main.py
```

### 4.2 Case 2: Pesticide Transport and Transformation

The required files are located in the `Case2` directory:

- `pesti_initial_new.mph`
- `pesti_new.mph`
- `pesti.dat`
- Python scripts in the same directory

After completing the COMSOL path configuration, execute:

```bash
cd CoPhree/Case2
python Main.py
```

Each case is started separately. Running one case does not automatically start the other.

## 5. Input and Output Files

### 5.1 Input Files

The main input files for the two benchmark cases are summarized below:

| Case | COMSOL models | PHREEQC database |
|---|---|---|
| Case 1 | `Case1_first.mph`, `Case1_second.mph` | `phreeqc.dat` |
| Case 2 | `pesti_initial_new.mph`, `pesti_new.mph` | `pesti.dat` |

The COMSOL models define the physical transport calculations, while the PHREEQC databases provide the geochemical data required for the corresponding simulations.

### 5.2 Results Directories

Each case has its own `Results` directory for storing the COMSOL input and output files used during data exchange between COMSOL and PHREEQC.

- `Case1/Results/` stores the data exchange files generated and used by Case 1.
- `Case2/Results/` stores the data exchange files generated and used by Case 2.

The two directories are independent. Files from one case should not be placed in the other case's `Results` directory.

Users should ensure that the corresponding `Results` directory exists and that the file paths configured in the COMSOL models point to the correct directory before starting a simulation.

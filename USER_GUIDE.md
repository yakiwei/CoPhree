
# User Guide: CoPhree Framework

This guide describes the input files, output files, configuration options, and execution procedures for the two benchmark cases provided with the CoPhree framework.

## 1. Inputs (What You Need to Provide)

CoPhree requires COMSOL models, PHREEQC databases, and corresponding Python scripts to perform the coupled simulations. The input files are organized separately for each benchmark case.

### 1.1 Case 1: Multicomponent Cation Exchange

The main input files include:

- `Case1_first.mph` and `Case1_second.mph`: COMSOL models defining the physical transport processes for the initial and subsequent simulation steps.
- `phreeqc.dat`: PHREEQC thermodynamic database used for geochemical calculations.
- Python scripts in the `Case1/` directory: Coordinate the COMSOL and PHREEQC calculations and data exchange.

### 1.2 Case 2: Pesticide Transport and Transformation

The main input files include:

- `pesti_initial_new.mph` and `pesti_new.mph`: COMSOL models defining the physical transport processes for the initial and subsequent simulation steps.
- `pesti.dat`: PHREEQC thermodynamic database used for geochemical calculations.
- Python scripts in the `Case2/` directory: Coordinate the COMSOL and PHREEQC calculations and data exchange.

Users should ensure that the COMSOL models and PHREEQC databases are accessible from the corresponding Python scripts before starting a simulation.

## 2. Outputs (What the Code Generates)

Simulation outputs are stored in the corresponding `Results/` directory of each benchmark case:

- `Case1/Results/`: Stores the output files generated during the multicomponent cation-exchange simulation.
- `Case2/Results/`: Stores the output files generated during the pesticide transport and transformation simulation.

During the coupling process, COMSOL exports physical transport data to text files. Python processes these data and transfers them to PHREEQC for geochemical calculations. The resulting geochemical data are subsequently written to text files and used as input for subsequent COMSOL simulation steps.

The output files include intermediate data exchanged between the two simulation programs and simulation results generated during the workflow. Their specific names and contents are determined by the corresponding Python scripts.

## 3. Configuration Options

Users can modify the simulation settings according to their modeling requirements.

### 3.1 Chemical Parameters

Geochemical conditions and reaction settings can be modified in the PHREEQC input strings defined in the corresponding `phreeqc_1.py` and `phreeqc_2.py` scripts.

Depending on the benchmark case, these settings may include solution composition, temperature, pH, pe, exchange reactions, and kinetic reaction parameters.

### 3.2 Exchanger Capacity

For Case 1, the exchange-site capacity is specified in the `EXCHANGE` block of the PHREEQC input configuration. Users can modify the exchange-site amount according to their modeling requirements.

### 3.3 Physical Transport Parameters

Physical parameters, including transport properties, boundary conditions, and initial conditions, can be modified directly in the corresponding COMSOL models.

### 3.4 Time-Stepping

The simulation time-step settings and the number of coupling steps are controlled by the corresponding Python workflow scripts and COMSOL models. Users should ensure that the time-step settings in both programs are consistent.

## 4. Running the Benchmark Cases

Each benchmark case is started through its corresponding `Main.py` script. Users only need to execute this main script; the individual Python modules do not need to be started manually.

### 4.1 Running Case 1

Navigate to the `Case1/` directory and execute:

```bash
python Main.py
```

### 4.2 Running Case 2

Navigate to the `Case2/` directory and execute:

```bash
python Main.py
```

After `Main.py` is executed, it coordinates the simulation workflow through the following Python modules:

- `main_1.py`: Performs the initial calculation workflow by calling `comsol_1.py` and `phreeqc_1.py`.
- `comsol_2.py`: Handles the subsequent COMSOL transport calculations.
- `phreeqc_2.py`: Handles the subsequent PHREEQC geochemical calculations.

The initial and subsequent calculations are coordinated by `Main.py` to enable sequential data exchange between COMSOL and PHREEQC throughout the simulation.

## 5. Expected Behavior and Reproducibility

When a benchmark case is executed, the Python scripts automatically coordinate the COMSOL and PHREEQC calculations and manage the data exchange between the two programs.

The general execution procedure consists of:

1. COMSOL performs the initial transport calculation.
2. The initial transport results are transferred to PHREEQC for geochemical calculations.
3. The subsequent COMSOL and PHREEQC calculations are coordinated through the corresponding Python modules.
4. The geochemical results are transferred back to COMSOL and used in subsequent transport calculations.
5. The simulation continues according to the specified coupling time steps.

The simulation outputs are saved in the corresponding `Results/` directory and can be inspected to examine the intermediate data exchange and final simulation results.

To reproduce the benchmark simulations reported in the associated paper, users should retain the provided COMSOL models, PHREEQC databases, and original simulation settings. The software versions and Python dependencies should also be consistent with those specified in `README.md`.

The two benchmark cases demonstrate the application of CoPhree to multicomponent cation exchange and pesticide transport and transformation, respectively. Modifications to the input models, geochemical reaction definitions, or coupling time-step settings may lead to results that differ from those reported in the paper.

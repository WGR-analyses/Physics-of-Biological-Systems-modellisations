# Modeling in Biological Systems: Assignment Collection

This repository contains a series of assignments completed for a course in Principles of Biological Systems. The projects explore various modeling techniques to understand complex biological phenomena, from gene expression and cell-fate decisions to epidemiology and multicomponent phase separation. The assignments are implemented primarily in Python using Jupyter Notebooks, with one assignment utilizing MATLAB.

## Dependencies

To run the Python code in this repository, you'll need a working Python environment with several scientific computing libraries.

### Python
The main libraries used are:
*   `stochpy`: For stochastic simulation using the Gillespie algorithm.
*   `numpy`: For numerical operations.
*   `matplotlib`: For plotting and data visualization.
*   `scipy`: For scientific computing, including ODE integration and clustering.
*   `numba`: For accelerating Python code via JIT compilation.
*   `tqdm`: For displaying progress bars.

You can install the required Python packages using pip:
```bash
pip install stochpy numpy matplotlib scipy numba tqdm
```

### MATLAB
Assignment 5 is a MATLAB script and requires a MATLAB installation to run.

## Assignment Overview

### Assignment 1: Stochastic Gene Expression
This assignment explores the fundamentals of stochasticity in biological processes. It uses `stochpy` to simulate a simple gene expression cascade (DNA → mRNA → Protein) and analyzes the resulting intrinsic noise. The simulation investigates how molecular counts and reaction rates affect the mean and standard deviation of protein levels.

*   **File:** `Assignment-1.html`
*   **Key Concepts:** Gillespie algorithm, stochastic simulation, intrinsic noise, gene expression.

### Assignment 2: Bistable Genetic Switch
This project analyzes a bistable genetic switch, a common motif in cellular decision-making. The assignment contrasts a deterministic model (using ordinary differential equations) with a stochastic one. It demonstrates how the system can settle into one of two stable states and how random fluctuations can induce switching between them.

*   **File:** `Assignment-2.html`
*   **Key Concepts:** Bistability, stability analysis, ordinary differential equations (ODEs), stochastic switching.

### Assignment 3: Stochastic Cell Fate Decision
This simulation models a cell fate decision process analogous to Notch-Delta signaling. It shows how two initially identical cells can differentiate into distinct types due to stochastic events. The model explores how initial molecular concentrations and reaction parameters influence the final outcome, highlighting the role of chance in developmental biology.

*   **File:** `Assignment-3.html`
*   **Key Concepts:** Cell fate determination, Notch signaling, symmetry breaking, stochastic modeling.

### Assignment 4: Epidemiological Modeling (SIR Model)
This assignment implements the classic Susceptible-Infected-Recovered (SIR) model to simulate the spread of an infectious disease. Starting with a basic model, it is then extended to include more complex dynamics such as vaccination, waning immunity, and lockdown-dependent transmission rates

*   **File:** `Assignment-4.html`
*   **Key Concepts:** SIR model, epidemiology, basic reproduction number (R0), vaccination strategies.

### Assignment 5: Cell Population Dynamics with Epigenetic Switching (MATLAB)
This assignment, written in MATLAB, creates a graphical user interface (GUI) to model the evolution of a cell population with two epigenetic states ("high" and "low"). Users can adjust parameters like noise, mean expression, and switching probabilities to see how they affect the total population size and the fraction of cells in each state over generations.

*   **File:** `Assignment-5.html` (from `Two_dosage_states_model2.m`)
*   **Key Concepts:** Population dynamics, epigenetic memory, gene expression noise, transition matrix models, MATLAB GUI.

### Assignment 6: Optimization and Multicomponent Phase Separation
This assignment is divided into two parts:
1.  **Function Optimization:** Implements a genetic-style algorithm to find the global minimum of a complex, multi-modal function, demonstrating a powerful technique for navigating rugged fitness landscapes.
2.  **Phase Separation:** Simulates the phase separation of a multicomponent fluid based on a given interaction matrix. The code implements an evolutionary algorithm to discover interaction parameters that reliably produce a target number of coexisting phases, based on the work of `Evolved interactions stabilize many coexisting phases in multicomponent fluids`.

*   **File:** `Assignment-6.html`
*   **Key Concepts:** Evolutionary algorithms, optimization, phase separation, interaction matrix, Flory-Huggins theory.

# Welcome to the harissa wiki!

## Useful links

### CI/CD
https://packaging.python.org/en/latest/guides/using-testpypi/
https://packaging.python.org/en/latest/tutorials/packaging-projects/#uploading-the-distribution-archives

https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow

### Documentation

[Numpy docstring style](https://numpydoc.readthedocs.io/en/latest/format.html#docstring-standard)

https://pypi.org/project/sphinx-autodoc-typehints/

https://pypi.org/project/sphinx-pyproject/

## Current Architecture

Generated with `pyreverse -o png harissa` from `pylint` package.

### Classes

![classes](https://github.com/harissa-framework/harissa/assets/98320221/ac8c3932-ec8d-4a3a-8e55-b23ec433eb2d)

### Packages

![packages](https://github.com/harissa-framework/harissa/assets/98320221/4eea517d-1fb9-409f-b1bd-8790b0729c91)


## New Architecture

This diagram was made with `mermaid`. See [mermaid diagram doc](http://mermaid.js.org/syntax/classDiagram.html) and/or [Github diagram doc](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
 for more information.

```mermaid
classDiagram
direction LR

class NetworkModel {
    + ndarray interaction
    + ndarray basal
    + ndarray creation_rna          // s[0]
    + ndarray creation_protein      // s[1]
    + ndarray degradation_rna       // d[0]
    + ndarray degradation_protein   // d[1]
    + ndarray burst_frequency_min   // a[0]
    + ndarray burst_frequency_max   // a[1]
    + ndarray burst_size            // a[2]
    + Inference inference
    + Simulation simulation
    
    %% + __init__(int | None n_genes=None, *, Inference inference, Simulation simulation)
    + fit(ndarray data) Inference.Result
    + simulate(ndarray timepoints, ndarray | None M0, ndarray | None P0, float | None burn_in) Simulation.Result
}

class Inference {
    <<Interface>>
    + run(ndarray data)* Inference.Result
}

class `Inference.Result` {
    <<DataClass>>
    + burst_frequency_min: np.ndarray | None
    + burst_frequency_max: np.ndarray | None
    + burst_size: np.ndarray | None
    + creation_rna: np.ndarray | None
    + creation_protein: np.ndarray | None
    + degradation_rna: np.ndarray | None
    + degradation_protein: np.ndarray | None
    + basal: np.ndarray | None
    + interaction: np.ndarray | None
}

Inference *-- `Inference.Result` : nested

class Hartree {
    + penalization_strength: float
    + tolerance: float
    + max_iteration: int
    + is_verbose: bool
    + use_numba: bool
    %% + __init__(float penalization_strength, float tolerance, int max_iteration, bool verbose, bool use_numba)
    + run(ndarray data) Inference.Result
}

class Cardamom {
    + run(ndarray data) Inference.Result
}

class Simulation {
    <<Interface>>
    + run(parameter: Simulation.Parameter)* Simulation.Result
}

class `Simulation.Parameter` {
    <<DataClass>>
    + initial_state: np.ndarray
    + time_points: np.ndarray
    + burst_frequency_min: np.ndarray
    + burst_frequency_max: np.ndarray
    + burst_size: np.ndarray
    + degradation_rna: np.ndarray
    + degradation_protein: np.ndarray
    + basal: np.ndarray
    + interaction: np.ndarray
}

class `Simulation.Result` {
    <<DataClass>>
    + time_points : ndarray
    + rna_levels : ndarray
    + protein_levels : ndarray
}

Simulation *-- `Simulation.Parameter` : nested
Simulation *-- `Simulation.Result` : nested 

class BurstyPDMP {
    + thin_adapt: bool
    + is_verbose: bool
    + use_numba: bool
    %% + __init__(bool thin_adapt, bool verbose, bool use_numba)
    + run(parameter: Simulation.Parameter) Simulation.Result
}

class ApproxODE {
    + is_verbose : bool
    + use_numba: bool
    %% + __init__(bool verbose, bool use_numba)
    + run(parameter: Simulation.Parameter) Simulation.Result
}

NetworkModel o-- Inference : Calibration
NetworkModel o-- Simulation : Simulation

Inference <|.. Hartree
Inference <|.. Cardamom

Simulation <|.. BurstyPDMP
Simulation <|.. ApproxODE

```
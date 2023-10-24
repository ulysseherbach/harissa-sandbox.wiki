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
    + ndarray degradation_rna         // d[0]
    + ndarray degradation_protein     // d[1]
    + ndarray burst_frequency_min   // a[0]
    + ndarray burst_frequency_max   // a[1]
    + ndarray burst_size            // a[2]
    + Inference inference
    + Simulation simulation
    
    + __init__(int | None n_genes=None, *, Inference inference=Hartree(), Simulation simulation=BrustyPDMP())
    + fit(ndarray data) None
    + simulate(ndarray timepoints) Simulation.Result
}

class Cascade {
    + __init__(int | None n_genes, autoactiv=False,*, Inference inference=Hartree(), Simulation simulation=BrustyPDMP())
}

class Tree {
    + __init__(int | None n_genes, autoactiv=False,*, Inference inference=Hartree(), Simulation simulation=BrustyPDMP())
}

class Inference {
    <<Interface>>
    + DataClass Result
    + run(ndarray data)* Inference.Result
}

class Hartree {
    + __init__(penalization_strength=1.0, tolerance=1e-5, max_iteration= 100, verbose=False, use_numba=True)
    + run(ndarray data) Inference.Result
}

class Cardamom {
    + run(ndarray data) Inference.Result
}

class Simulation {
    <<Interface>>
    + DataClass Result
    + run(ndarray timepoints)* Simulation.Result
}

class BrustyPDMP {
    + __init__(M0=None, P0=None, burnin=None, thin_adapt=True, verbose=False, use_numba=True)
    + run(ndarray nptimepoints) Simulation.Result
}

class ApproxODE {
    + __init__(M0=None, P0=None, burnin=None, verbose=False, use_numba=True)
    + run(ndarray timepoints) Simulation.Result
}

NetworkModel <|-- Tree
NetworkModel <|-- Cascade
NetworkModel o-- Inference : Calibration
NetworkModel o-- Simulation : Simulation

Inference <|-- Hartree
Inference <|-- Cardamom

Simulation <|-- BrustyPDMP
Simulation <|-- ApproxODE

```
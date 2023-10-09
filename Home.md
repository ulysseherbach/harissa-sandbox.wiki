# Welcome to the harissa wiki!

## Useful links

https://packaging.python.org/en/latest/guides/using-testpypi/

https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow

## New Architecture

This diagram was made with `mermaid`. See [mermaid diagram doc](http://mermaid.js.org/syntax/classDiagram.html) for more information.

```mermaid
classDiagram
direction LR
class NetworkModel {
    + ndarray interation
    + ndarray basal
    + ndarray creation_rna          // s[0]
    + ndarray creation_protein      // s[1]
    + ndarray degration_rna         // d[0]
    + ndarray degration_protein     // d[1]
    + ndarray burst_frequency_min   // a[0]
    + ndarray burst_frequency_max   // a[1]
    + ndarray burst_size            // a[2]
    + Inference inference
    + Simulation simulation

     
    + __init__(int | None n_genes=None)
    + fit(ndarray data, ...) void
    + simulate(ndarray timepoints, ...) dict
}

class Cascade {
    + __init__(int | None n_genes, autoactiv=False)
}

class Tree {
    + __init__(int | None n_genes, autoactiv=False)
}

class Inference {
    <<Interface>>
    + run(ndarray data, ...)* dict
}

class Hartree {
    + run(ndarray data, ...) dict
}
class Cardamom {
    + run(ndarray data, ...) dict
}

class Simulation {
    <<Interface>>
    + run(ndarray timepoints, ...)* ndarray
}

class BrustyPDMP {
    + run(ndarray nptimepoints, ...) ndarray
}
class BrustyPDMP_fast {
    + run(ndarray timepoints, ...) ndarray
}
class ApproxODE {
    + run(ndarray timepoints, ...) ndarray
}


NetworkModel <|-- Tree
NetworkModel <|-- Cascade
NetworkModel o-- Inference : Calibration
NetworkModel o-- Simulation : Simulation

Inference <|-- Hartree
Inference <|-- Cardamom
Simulation <|-- BrustyPDMP
Simulation <|-- BrustyPDMP_fast
Simulation <|-- ApproxODE

```
# GNN-Model

# GNN-Model

Research code for classifying supernovae with clustering methods and graph neural networks (GNNs), following the methodology of Burrow et al. (2020) and applied to Type Iax supernovae. This is a work-in-progress repository, not a packaged library.

**Author:** Prathamesh Sanjay Kadam, [https://prathamesh-kadam.github.io](https://prathamesh-kadam.github.io)

## Background

Burrow et al. (2020), "Carnegie Supernova Project: Classification of Type Ia Supernovae" (ApJ 901, 154, doi:10.3847/1538-4357/abafa2), use Gaussian mixture models (GMMs) to show that the four groups of the Branch diagram are well defined statistically. They work in a parameter space built from the pseudo-equivalent widths of Si II λ6355 and Si II λ5972, the Si II velocity and the B-band absolute magnitude.

This repository follows that approach. It reproduces the GMM and spectral-clustering steps on the same kind of spectral parameters, builds graph representations of the measured parameters, and uses a graph neural network to classify and sub-classify supernovae.

## Contents

| Notebook | Purpose |
|---|---|
| `Accessing_the_data_from_website.ipynb` | Loads the supernova data from the online source used in the analysis. |
| `Burrow_Gmm_model.ipynb` | Gaussian mixture models of the Branch-diagram parameters, following Burrow et al. (2020). |
| `Branch_spectral_clustering.ipynb` | Spectral clustering of the Branch-diagram parameter space, for comparison with the GMM groupings. |
| `Proper_Nodes&Edges_Code.ipynb` | Constructs the graph (nodes and edges) from the measured parameters, used as input to the GNN. |
| `burrow2020_gnn_replication_v5 (1).ipynb` | Graph neural network version of the Burrow et al. (2020) classification task. |
| `for_112_new_data_(11_02_2026).ipynb`, `for_112_new_data_(18_02_2026).ipynb` | Application of the approach to a new data set; dated working versions (11 and 18 February 2026). |
| `Last_code_on_my_understanding.ipynb` | Most recent consolidated working version of the analysis. |

## Suggested order

1. Data access
2. GMM and spectral clustering
3. Graph construction
4. GNN notebooks, then the new-data notebooks

## Environment

Python 3 with PyTorch, PyTorch Geometric, scikit-learn, NumPy, SciPy, pandas and Matplotlib, run in Jupyter.

## Status

Draft research code. The notebooks have not been cleaned or tested for use by others, and some cells may depend on local data paths.

## Related work not included here

I am also working on a separate model that reconstructs the 3D structure of gas in galaxies from 2D telescope images, using a conditional invertible neural network that returns a posterior over possible structures, not a single answer. So far it covers density and dust temperature, in star-forming regions and around stellar explosions. This work is preliminary, has not been applied to cosmological data, and its code is not part of this repository yet.

## License

Copyright (c) 2026 Prathamesh Sanjay Kadam. All rights reserved.

## Contact

kprathamesh02d@gmail.com

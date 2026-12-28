---
"title:": Gravity Inversion with simPEG
---
# simPEG All Notes

This is where I will store all notes and documentation as I work through a project that looks into gravity inversion using Pythons simPEG library and learn more about the intersection of Data Science with Geophysics. 

The **three** relevant simPEG tutorial notebooks are linked as follows (all notes are adapted from simPEGs official documentation page): 

1.) https://simpeg.xyz/user-tutorials/fwd-gravity-anomaly-3d/ - 3D Forward Simulation of Gravity Anomaly Data

2.) https://simpeg.xyz/user-tutorials/inv-gravity-anomaly-3d/ - 3D Inversion of Gravity Anomaly Data 

3.) https://simpeg.xyz/user-tutorials/weighting-strategies/ - Comparing weighting strategy with Inversion of surface Gravity Anomaly Data

## Scope

This section contains all my notes I write as I learn and make progress on this project. My goal here is to learn how to implement AI into my daily work and learn something new in Geophysics and AI

## Notes

#### The Tutorial Notebooks 

- [[3D Forward Simulation of Gravity Anomaly Data]] - This tutorial notebook notes will cover how to simulate gravity data with simPEG using 3D structures, defining a tensor mesh and how to design one for gravity simulation, how to use a density contrast model to predict gravity anomaly data, and other topics. 

- [[3D Inversion of Gravity Anomaly Data]] - How to invert gravity anomaly data to uncover the underlying density contrast model. Learn about how geophysical inversion is carried out in simPEG, how to assign appropriate uncertainties to gravity anomaly data, how to design and choose a suitable mesh, and how to direct and decide various factors and parameters in the process of inversion. 

	- This notebook will look into the weighted least squares inversion method for a simple square mesh and compare that to an iteratively re-weighted least squares (IRLS) inversion for a tree mesh 

- [[Comparing Weighting Strategy with Inversion of Surface Gravity Anomaly Data]] -  Comparing the two weighting strategies defined and introduced earlier in [[3D Inversion of Gravity Anomaly Data]]. How to set regularization weights and so on...


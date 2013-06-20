Welcome to the fenicstools wiki!

The fenicstools repository contains postprocessing tools for the [FEniCS](fenicsproject.org) problem solving environment. The tools were developed primarily because of an interesting problem we faced when our simulations were becoming larger on remote clusters, whereas our laptops were still relatively small. We could run simulations, but we could not visualize our results! With fenicstools it is possible to slice any geometry and store these slices to vtk-files. A simulation we did for cerebro spinal fluid illustrates this nicely. The simulation used 30 million elements divided up between approximately 100 compute cores, and if we stored the entire solution to a vtk-file, then it certainly required more than the 8 GB of RAM memory available on my laptop to have a look at it. Storing the results in only certain slices of the geometry visualization could be performed easily.

<p align="center">
  <img src="https://raw.github.com/mikaem/fenicstools/master/figs/csf_sliced2.png" alt="CSF flow"/>
</p>

Alternatively you can also extract data for a 3D box for some interesting part of you geometry. The data can still be dumped to vtk and visualized using, e.g., [ParaView](http://www.paraview.org).

The tools in this repository have mainly been developed to be used for large scale simulations of fluid flow in general and especially turbulent flow. However, the tools should be applicable for all sort of simulations using the FEniCS problem solving environment. 

The backbone of this repository is found in the Probe folder that contains C++ implementations of 4 classes called
* [Probe](https://github.com/mikaem/fenicstools/wiki/Single-Probe)
* [Probes](https://github.com/mikaem/fenicstools/wiki/Multiple-Probes)
* [[StatisticsProbe]]
* [[StatisticsProbes]]

The last two are intended only for turbulence simulations.

Other than that there are some convenience functions and classes in the python file _Probe.py_. The most important is the class _StructuredGrid_, which can be used to set probes in a 2D slice or a 3D box. 
* [[StructuredGrid]]

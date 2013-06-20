Welcome to the fenicstools wiki!

The fenicstools repository contains postprocessing tools for the [FEniCS](fenicsproject.org) problem solving environment. The tools were developed primarily because of an interesting problem we faced when our simulations were becoming larger on remote clusters, whereas our laptops were still relatively small. We could run simulations, but we could not visualize our results! With fenicstools it is possible to slice any geometry and store these slices to vtk-files. A simulation we did for cerebro spinal fluid illustrates this nicely. The simulation used 30 million elements divided up between 100 compute cores, and if we stored the entire solution to a vtk-file, then it certainly required more than the 8 GB of RAM memory available on my laptop. It was not difficult to visualize the slices though.

![csf_sliced](https://raw.github.com/mikaem/fenicstools/master/figs/csf_sliced2.png)

Alternatively you can also extract data for a 3D box for some interesting part of you geometry. The data can still be dumped to vtk and visualized using, e.g., [ParaView](http://www.paraview.org).
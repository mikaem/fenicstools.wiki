DofMapPlotter is a tool developed to address the following questions that appear rather frequently
on the [FEniCS Q&A](http://fenicsproject.org/qa/questions) forum:

1. I have a _Function_ `u` from _FunctionSpace(mesh, 'CG', 1)_ and I'd like to modify its value at the
   first mesh vertex but `u.vector()[0]` changes the function value at different vertex. Why is that? 
2. How do I turn a _CellFunction_ into a DG0 _Function_?
3. Given a 2d mesh and a _Function_ `u` from _VectorFunctionSpace_, are the degrees of freedom(dofs) of
   `u` in the first half of `u.vector()`?
4. Any question where the answer is a reference to `vertex_to_dof_map` or `dof_to_vertex_map`.
   
DOLFIN's [DofMap](https://bitbucket.org/fenics-project/dolfin/src/master/dolfin/fem/DofMap.h) class is at the heart of answers to all these questions. Broadly speaking, the class is responsible for deciding "where" dofs of given function space are located. While dofs may coincide with mesh entities (e.g. CG1 dofs being function evaluations at mesh vertices coincide with mesh vertices) numbering of the two is different in general. `DofMapPlotter` highlights the difference between these numberings by letting user plot the mesh entity numbering alongside the dof numbering.

The following code illustrates how `DofMapPlotter` can be used to answer question 1.
```python
from dolfin import *
from fenicstools import DofMapPlotter
mesh = UnitSquareMesh(5, 5)
V = FunctionSpace(mesh, 'CG', 1)
dmp = DofMapPlotter(V)
dmp.plot()
dmp.show()
```
Pressing **C**, **E**, **v** with mouse hovering over cells 0 and 1 and **d** with mouse over cell 40 and 41 will light
up cell and edge indices for the entire mesh and vertex and dof indices in cells 0, 1 and
40, 41 respectively. Thus we see that first mesh vertex is located at [0, 0] while the first dof is located
at [0, 1]. The assignement `u.vector[0]` thus modifies the function's value at [0, 1].

![CG1 scalar](https://github.com/MiroK/fenicstools/raw/dofmapplot/fenicstools/dofmapplotter/img/cg.png)

To answer question 3 with `DofMapPlotter` run
```python
from dolfin import *
from fenicstools import DofMapPlotter
mesh = UnitSquareMesh(5, 5)
V = VectorFunctionSpace(mesh, 'CG', 1)
dmp = DofMapPlotter(V)
dmp.plot(0)
dmp.show()
```
Pressing **D** with mouse in the figure results in the plot showing degrees of freedom of the first
component of the vector function space. We see that they are only even numbers, so they don't make
up first half of `u.vector()`.

![CG1 vector](https://github.com/MiroK/fenicstools/raw/dofmapplot/fenicstools/dofmapplotter/img/vector_cg.png)

To conclude the showcase of `DofMapPlotter`, we explore dofs of a *MixedFunctionSpace* constructed from 
Taylor-Hood P2-P1 elements.
```python
from dolfin import *
from fenicstools import DofMapPlotter

domain = Rectangle(-1, -1, 1, 1)
mesh = Mesh(domain, 3)

V = VectorFunctionSpace(mesh, 'CG', 2)
Q = FunctionSpace(mesh, 'CG', 1)
M = MixedFunctionSpace([V, Q])

dmp = DofMapPlotter(M)
dmp.plot()       # All dofs of M
dmp.plot(sub=0)  # Dofs of M that belong to V
dmp.plot(sub=1)  # Dofs of M that belong to Q
dmp.show()
``` 
The first call to `dmp.plot` has no arguments and will give us all degrees of freedom of `M`. Thus we see
dofs clustering at vertices, for both CG2 and CG1 finite elements have dofs there. 
<p align="center">
  <img src="https://github.com/MiroK/fenicstools/raw/dofmapplot/fenicstools/dofmapplotter/img/TH_all.png" width="640" height="640" alt="TH_all"/>
</p>
Calling `dmp.plot` with `sub` argument we can get dofs of subspaces of `M`. In our case the first subspace
is the *VectorFunctionSpace* (the dofs come in tuples) while the second subspace is *FunctionSpace* and so
we get single dofs.
<p align="center">
  <img src="https://github.com/MiroK/fenicstools/raw/dofmapplot/fenicstools/dofmapplotter/img/TH_0.png" width="320" height="320" alt="TH_0"/>
  <img src="https://github.com/MiroK/fenicstools/raw/dofmapplot/fenicstools/dofmapplotter/img/TH_1.png" width="320" height="320" alt="TH_1"/>
</p>

Further use of `DofMapPlotter` is shown in [demo_DofMapPlotter.py](https://github.com/mikaem/fenicstools/blob/master/demo/demo_DofMapPlotter.py). Final word of warning. Unlike other tools from fenicstools collection, `DofMapPlotter` is not written for performance. Combining complex function spaces with large meshes can result in significant times required to render the plot.

<p align="center"><strong>Happy dofmap-plotting!</strong></p>

<p align="center">
  <img src="https://github.com/MiroK/fenicstools/raw/dofmapplot/fenicstools/dofmapplotter/img/p0.png" width="320" height="320" alt="0parallel_CR_DG0_CG1"/>
<img src="https://github.com/MiroK/fenicstools/raw/dofmapplot/fenicstools/dofmapplotter/img/p1.png" width="320" height="320" alt="1parallel_CR_DG0_CG1"/>
<p align="center">DofMapPlotter running in parallel with <a href="http://xkcd.com/">xkcd</a> mode enabled.</p>
</p>
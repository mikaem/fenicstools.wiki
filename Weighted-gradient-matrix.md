The module _WeightedGradient.py_ contains a function for computing a weighted gradient matrix. Using the weighted gradient matrix, the gradient of a _P1_ _Function_ may be computed very fast using merely a single matrix vector product. The gradient can be computed on a continuous Lagrange space of any degree. 

```python
from dolfin import *
from fenicstools.WeightedGradient import weighted_gradient_matrix

mesh = UnitSquareMesh(10, 10)
V = FunctionSpace(mesh, "CG", 1)
V2 = FunctionSpace(mesh, "CG", 2)

# Set an exact solution
p = interpolate(Expression("sin(x[0])*cos(x[1])"), V)
dpdxe = interpolate(Expression("cos(x[0])*cos(x[1])"), V)
dpdye = interpolate(Expression("-sin(x[0])*sin(x[1])"), V)

# Compute gradient of p on V
dP = weighted_gradient_matrix(mesh, (0, 1), 1)
dpdx = Function(V)
dpdy = Function(V)
dpdx.vector()[:] = dP[0]*p.vector()
dpdy.vector()[:] = dP[1]*p.vector()
plot(dpdx, title="pressure gradient on V from WeightedGradient")

# Compute gradient of p on V2
dP = weighted_gradient_matrix(mesh, (0, 1), 2) # <-- 2 for degree
dpdx2 = Function(V2)
dpdy2 = Function(V2)
dpdx2.vector()[:] = dP[0]*p.vector()
dpdy2.vector()[:] = dP[1]*p.vector()
plot(dpdx2, title="pressure gradient on V2 from WeightedGradient")

# Compute gradient using regular projection
dpdxp1 = project(p.dx(0), V)
dpdxp2 = project(p.dx(0), V2)
plot(dpdxp1, title="pressure gradient on V from project")
plot(dpdxp2, title="pressure gradient on V2 from project")

# Error
plot((dpdx-dpdxe)**2, title="Error weighted gradient")
plot((dpdxp1-dpdxe)**2, title="Error project")

```

The two last plots are shown here, the weighted gradient error on the left and project on the right.
<p align="center">
  <img src="https://raw.github.com/mikaem/fenicstools/master/figs/Error_wg.png" width="320" height="280" alt="Error weighted gradient"/>
<img src="https://raw.github.com/mikaem/fenicstools/master/figs/Error_project.png" width="320" height="280" alt="Error project"/>
</p>

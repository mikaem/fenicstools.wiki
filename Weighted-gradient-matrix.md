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

# Compute gradient of p on V2
dP = weighted_gradient_matrix(mesh, (0, 1), 2) # <-- 2 for degree
dpdx2 = Function(V2)
dpdy2 = Function(V2)
dpdx2.vector()[:] = dP[0]*p.vector()
dpdy2.vector()[:] = dP[1]*p.vector()

# Compute gradient using regular projection
dpdxp1 = project(p.dx(0), V)
dpdxp2 = project(p.dx(0), V2)

# Error
plot((dpdx-dpdxe)**2, title="Error weighted gradient")
plot((dpdxp1-dpdxe)**2, title="Error project")

```

```python
from dolfin import *
from pylab import loglog, show, legend, title, xlabel, text, ylabel, figure
from fenicstools.WeightedGradient import weighted_gradient_matrix
        
class PeriodicDomain(SubDomain):

    def inside(self, x, on_boundary):
        return bool((near(x[0], 0) or near(x[1], 0)) and 
            (not ((near(x[0], 0) and near(x[1], 2)) or 
                    (near(x[0], 2) and near(x[1], 0)))) and on_boundary)

    def map(self, x, y):
        if near(x[0], 2) and near(x[1], 2):
            y[0] = x[0] - 2.0
            y[1] = x[1] - 2.0
        elif near(x[0], 2):
            y[0] = x[0] - 2.0
            y[1] = x[1]
        else:
            y[0] = x[0]
            y[1] = x[1] - 2.0

constrained_domain = PeriodicDomain()
for vel_deg in (1, 2):
    err_reg = []
    err_wg = []
    hmin = []
    h = []
    for N in range(10, 100, 10):
        mesh = RectangleMesh(0, 0, 2, 2, N, N)
        Q = FunctionSpace(mesh, "CG", 1, constrained_domain=constrained_domain) 
        V = FunctionSpace(mesh, "CG", vel_deg, constrained_domain=constrained_domain)  

        # Exact solution
        p = interpolate(Expression("sin(pi*x[0])*cos(pi*x[1])"), Q)
        dp_exact = interpolate(Expression("pi*cos(pi*x[0])*cos(pi*x[1])"), V)
        dp_exact.update()

        u = TrialFunction(V)
        v = TestFunction(V)

        dp_regular = project(p.dx(0), V)

        dP = weighted_gradient_matrix(mesh, 0, vel_deg, constrained_domain=constrained_domain)
        dp_wg = Function(V)
        dp_wg.vector()[:] = dP * p.vector() 

        err_reg.append(errornorm(dp_regular, dp_exact, degree_rise=0))
        err_wg.append(errornorm(dp_wg, dp_exact, degree_rise=0))
        h.append(V.dim())
        hmin.append(mesh.hmin())

    figure()
    loglog(hmin, err_reg, 'b')
    loglog(hmin, err_wg, 'r')

    legend(("project", "WG"))
    title("Errornorm of projecting p.dx(0) onto P{}".format(vel_deg))
    ylabel("Errornorm")
    xlabel("mesh.hmin()")
    if vel_deg == 1:
        text(0.08, 5e-4, "$O(h^4)$")
        text(0.06, 0.05, "$O(h^2)$")
    else:
        text(0.06, 0.05, "$O(h^2)$")
        
show()

```

The two last plots are shown here, the weighted gradient error on the left and project on the right.
<p align="center">
  <img src="https://raw.github.com/mikaem/fenicstools/master/figs/Error_wg.png" width="320" height="280" alt="Error weighted gradient"/>
<img src="https://raw.github.com/mikaem/fenicstools/master/figs/Error_project.png" width="320" height="280" alt="Error project"/>
</p>

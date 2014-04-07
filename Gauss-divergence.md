The module [GaussDivergence.py](https://github.com/mikaem/fenicstools/blob/master/fenicstools/GaussDivergence.py) contains a function for computing divergence of any _GenericFunction_ object. It is an
alternative to computing the divergence by projection. The method uses Gauss theorem on each cell, computing divergence in the cell by integrating normal fluxes over the cell's boundary. The resulting divergence is represented in DG0 function space and its rank depends on rank of the input. The most typical case, computing divergence of a vector field, leads to scalar divergence field, i.e. rank 0. Further, computing divergence of a scalar(rank 0) or tensor(rank 2) field yields vector divergence field(rank 1). The following script shows simple usage of the method.

```python
from dolfin import *
from fenicstools import gauss_divergence

# Compute divergence of vector field
u = Expression(('sin(pi*x[0]*x[1])', 'cos(pi*x[0]*x[1])'))
divu_exact = Expression('pi*(cos(pi*x[0]*x[1])*x[1] - sin(pi*x[0]*x[1])*x[0])')

mesh = UnitSquareMesh(100, 100)
V = VectorFunctionSpace(mesh, 'CG', 1)

# Use expression
divu = gauss_divergence(u, mesh)
plot(divu, title='Div(u) from Expression')

# Use function
u = interpolate(u, V)
divu = gauss_divergence(u)
plot(divu, title='Div(u) from CG1 function')

# Compare with the exact divergence
S = FunctionSpace(mesh, 'DG', 0)
divu_exact = interpolate(divu_exact, S)
plot(divu_exact, title='Exact div(u) in DG0')

interactive()
```
The convergence rate of the method is investigated with the following script.

```python
from dolfin import *
from fenicstools import gauss_divergence
from pylab import loglog, show, legend, title, xlabel, text, ylabel, figure,\
    axis
from numpy import zeros

def gauss_divergence_error(mesh, u_exact, divu_exact):
    # Compute the divergence with Gauss theorem
    cr_divu = gauss_divergence(u_exact, mesh=mesh)

    # Represent the exact divergence on DG
    rank = divu_exact.value_rank()
    if rank == 0:
        DG = FunctionSpace(mesh, 'DG', 0)
    elif rank in [1, 2]:
        DG = VectorFunctionSpace(mesh, 'DG', 0)
    divu = interpolate(divu_exact, DG)

    # Compute the l^oo and l^1 norms
    divu.vector().axpy(-1, cr_divu.vector())
    error_Loo = divu.vector().norm('linf')/DG.dim()
    error_L2 = divu.vector().norm('l2')/DG.dim()
    h = mesh.hmin()

    return h, error_Loo, error_L2

# Create sequence of refined meshes
meshes = [UnitSquareMesh(N, N) for N in [20, 40, 80, 160]]

# Create a dictionary of [u, divu] for u scalar, vector, tensor
test_cases = {}

# Scalar
u_exact = Expression('sin(pi*x[0]*x[1])')
divu_exact = Expression(('cos(pi*x[0]*x[1])*pi*x[1]',
                         'cos(pi*x[0]*x[1])*pi*x[0]'))
test_cases['scalar'] = [u_exact, divu_exact]

# Vector
u_exact = Expression(('sin(pi*x[0])', 'cos(2*pi*x[1])'))
divu_exact = Expression('pi*(cos(pi*x[0]) - 2*sin(2*pi*x[1]))')
test_cases['vector'] = [u_exact, divu_exact]

# Tensor
u_exact = Expression((('sin(pi*x[0])', 'cos(pi*x[1])'),
                      ('-cos(pi*x[0])', 'sin(2*pi*x[1])')))
divu_exact = Expression(('cos(pi*x[0])*pi - sin(pi*x[1])*pi',
                         'sin(pi*x[0])*pi + cos(2*pi*x[1])*2*pi'))
test_cases['tensor'] = [u_exact, divu_exact]

# Run the test
n = len(meshes)
for quantity in test_cases:
    hs = zeros(n)
    eLoos = zeros(n)
    eL2s = zeros(n)
    print 'Computing divergence of', quantity
    for i, mesh in enumerate(meshes):
        h, eLoo, eL2 = gauss_divergence_error(mesh, *test_cases[quantity])
        hs[i] = h
        eL2s[i] = eL2
        eLoos[i] = eLoo

    # Plot the errornorms
    figure()
    loglog(hs, eLoos, 'b', label=r'$l^{\infty}$')
    loglog(hs, eL2s, 'r', label=r'$l^2$')
    loglog(hs, hs**3, 'b:', label=r'$O(h^3)$')
    loglog(hs, hs**2, 'r:', label=r'$O(h^2)$')

    legend(loc=4)
    title('Error of computed divergence of {}'.format(quantity))
    ylabel(r'error')
    xlabel(r'$h$')
    axis('tight')

show()
```
The script produces plots of convergence rate that show cubic and quadratic convergence rates 
in $l^{\infty}$ and $l^{2}$ norms respectively.

<p align="center">
  <img src="https://raw.github.com/wiki/mikaem/fenicstools/figs/gauss_scalar.png" width="320" height="200" alt="Error scalar"/>
<img src="https://raw.github.com/wiki/mikaem/fenicstools/figs/gauss_vector.png" width="320" height="200" alt="Error vector"/>
<img src="https://raw.github.com/wiki/mikaem/fenicstools/figs/gauss_tensor.png" width="320" height="200" alt="Error tensor"/>
</p>
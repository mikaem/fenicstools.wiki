 A `Probe` class contains all the information that is required to `eval` a `Function` in the same position as many times as you like. Here is a code snippet to illustrate how it works. Create first some solution in the shape of a dolfin `Function`:
```python
from dolfin import *
mesh = UnitSquare(10, 10)
V = FunctionSpace(mesh, 'CG', 1)
u = interpolate(Expression("sin(x[0]*pi)*cos(x[1]*pi)"), V)
```
Now to compute the value of `u` at a position `x=(0.2, 0.3)` one might do:
```python
from numpy import array
x = array([0.2, 0.4])
p = u(x)
```
The same can be accomplished using the `Probe` class.
```python
from fenicstools import *
probe = Probe(x, V)
probe(u)
```
The difference from `u(x)` becomes apparent only when you you want to recompute the probe value many times, for example in a time series solution. Recomputing the probe value again is much cheaper using the Probe class because everything required to probe the `Function` in position `x` is precomputed and stored in the class. One would then simply do:
```python
for i in range(1000):
    probe(u)
```
whereas the regular `dolfin` eval would have to
```python
from numpy import zeros
p = zeros(1000)
for i in range(1000):
    p[i] = u(x)
```

The solution from evaluation number 10, or all the solutions, can be retrieved using
```python
probe[10]              # Get value of probe evaluation number 10
probe.get_probe_sub(0) # Get an array containing all values (equal to p)
```

The `Probe` class works for any `MixedSpace` as well
```python
W = VectorFunctionSpace(mesh, 'CG', 1)
w = interpolate(Expression(("sin(x[0]*pi)", "cos(x[1]*pi)")), W)
probeW = Probe(x, W)
probeW(w)
probeW[0]                # returns (sin(0.2*pi), cos(0.4*pi))
probeW(w)                # One more evaluation
probeW.get_probe_sub(0)  # Get the values for the 1st subspace W[0] (sin(0.2*pi), sin(0.2*pi))
probeW.get_probe_sub(1)  # Get the values for the 2nd subspace W[1] (cos(0.4*pi), cos(0.4*pi))
```
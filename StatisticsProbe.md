_StatisticsProbe_ is a class that can be used to probe a position and for sampling statistics. It is intended for use with turbulence simulations where one typically is interested in average velocites and covariances like the Reynolds stress tensor.

A _StatisticsProbe_ is used much like the _Probe_ class, but there are som significant differences
```python
mesh = UnitCubeMesh(10, 10, 10)
V = FunctionSpace(mesh, 'CG', 1)
VV = VectorFunctionSpace(mesh, 'CG', 1)
x = array([0.2, 0.4])
segregatedprobe = StatisticsProbe(x, V, True)
vectorprobe = StatisticsProbe(x, VV, False)

``` 
The two probes do exactly the same thing.
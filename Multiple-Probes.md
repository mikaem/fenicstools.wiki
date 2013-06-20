The _Probes_ class can be used to set a collection of _Probe_ classes. To probe three locations defined by the _x_ array, do
```python
x = array([[0.2, 0.3], 
           [0.3, 0.4],
           [0.6, 0.7]])
probes = Probes(x.flatten(), V)
probes(u)   # evaluate the Function u once at all probe locations
```
The _probes_ object can be iterated over
```python
for i, probe in probes:
    print i, probe
``` 

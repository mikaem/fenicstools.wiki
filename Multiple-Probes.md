The _Probes_ class can be used to set a collection of _Probe_ classes. To probe three locations defined by the _x_ array, do
```python
x = array([[0.2, 0.3], 
           [0.3, 0.4],
           [0.6, 0.7]])
probes = Probes(x.flatten(), V)
probes(u)   # evaluate the Function u once at all 3 probe locations
```
The _probes_ object can be iterated over
```python
for i, probe in probes:
    print i, probe
```

and the results can be retained collectively
```python
probes(u); probes(u)
probes.array()   # return array of all probes at all times (Here a (3, 2) matrix)
probes.array(1)  # return array of all probes at time instance 1 (Here a vector of length 3)
``` 

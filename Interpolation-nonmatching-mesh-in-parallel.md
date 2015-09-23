With the function `interpolate_nonmatching_mesh_any` it is possible to interpolate from a Function on one mesh to a Function of the same space, but on a different mesh. An example for a Nedelec element is shown below.
```python
    from dolfin import *
    from fenicstools import interpolate_nonmatching_mesh_any
    import numpy

    # Create two different meshes on the same domain
    mesh1 = UnitSquareMesh(2, 2)
    mesh2 = UnitSquareMesh(4, 4)

    V1 = FunctionSpace(mesh1, "Nedelec 1st kind H(curl)", 2)
    V2 = FunctionSpace(mesh2, "Nedelec 1st kind H(curl)", 2)

    f = Expression(("x[0]", "x[1]"))
    u1 = interpolate_nonmatching_mesh_any(f, V1)

    # Interpolate to nonmatching mesh
    u2 = interpolate_nonmatching_mesh_any(u1, V2)

    # Validation
    u3 = interpolate_nonmatching_mesh_any(f, V2)

    assert numpy.allclose(u2.vector().array(), u3.vector().array())
```
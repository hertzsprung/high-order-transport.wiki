## What is the motivation for high-order transport schemes?
  - high-order is more efficient than using finer mesh spacing ([Waruszewski et al. 2018](https://doi.org/10.1016/j.jcp.2018.01.005), more citations needed, controversial)
  - high-order can reduce dispersion and diffusion errors ([Ullrich and Jablonowski 2012](https://doi.org/10.1016/j.jcp.2012.04.024);  [Waruszewski et al. 2018](https://doi.org/10.1016/j.jcp.2018.01.005))
  - high-order increases the effective resolution ([Ullrich 2014](https://doi.org/10.1002/qj.2226))
  - avoids artifacts at cubed-sphere panel boundaries ([McCorquodale et al. 2015](https://doi.org/10.2140/camcos.2015.10.121))

What are the disadvantages of high-order?
 - high-order convergence relies on sufficient smoothness but rough fields are common in the atmosphere ([Holdaway et al. 2008](https://doi.org/10.1002/fld.1644))
 - spurious oscillations? (e.g. think: cubic polynomials can be more oscillatory than linear or quadratic)

## Review (classes of) high-order schemes already tried in atmospheric models
  - what was the motivation for their particular formulation?
  - are they designed for particular types of mesh?
  - how do they behave in the presence of mesh distortions?
  - what are their computational characteristics?
  - what tests were performed?

### Lax-Wendroff
* Cauchy-Kowalevski procedure

### Godunov/MUSCL methods
* Riemann solvers

## Review classes of high-order schemes that haven't been tried in atmospheric models
  - do any obtain higher-order convergence with less smooth fields?

* WENO
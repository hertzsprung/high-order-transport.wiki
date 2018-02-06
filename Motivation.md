## What is the motivation for high-order transport schemes?
  - it's more efficient than increasing mesh resolution? (citations needed, controversial)
  - convergence is worse for less smooth fields: [Holdaway et al. 2008](https://doi.org/10.1002/fld.1644) explore the underlying theory of this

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
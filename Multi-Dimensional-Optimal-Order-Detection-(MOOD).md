**[Clain et al. 2011](https://doi.org/10.1016/j.jcp.2011.02.026)** *A high-order finite volume method for systems of conservation laws—Multi-dimensional Optimal Order Detection (MOOD)*

* a posteriori detection
* arbitrary quadrilaterals
* more efficient than WENO

**[Diot et al. 2012](https://doi.org/10.1016/j.compfluid.2012.05.004)** *Improved detection criteria for the Multi-dimensional Optimal Order Detection (MOOD) on unstructured meshes with very high-order polynomials*

* extension to very high-order polynomial reconstruction
* extension to non-conformal unstructured meshes

**[Loubère et al. 2015](https://doi.org/10.4208/cicp.181113.140314a)** *A new family of high order unstructured MOOD and ADER finite volume schemes for multidimensional systems of hyperbolic conservation laws*

* "The recently developed Multi-dimensional Optimal Order Detection (MOOD) concept has proposed
an a posteriori approach to the problem of limitation. Indeed the mojo of this paradigm is
to run a spatially unlimited high-order finite volume scheme to get a candidate solution. Then the
validity of the candidate solution is tested against a set of predefined admissibility criteria. Some
cells are marked as ’acceptable’ and are therefore valid. Some others may be locally marked as ’problematic’
if they do not pass the detection process. These cells and their neighbors are consequently
locally recomputed using polynomial reconstructions of a lower degree. Thus, after decrementing the
polynomial degree and local recomputing of the solution, a new candidate solution is obtained. That
solution is again tested for validity and the decrementing procedure re-applies, if necessary"
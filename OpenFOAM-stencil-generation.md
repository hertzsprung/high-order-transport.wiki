**`UpwindCorrFitScheme::correction(volField<Type>)`**

Constructs an `extendedUpwindCellToFaceStencilNew` by calling `upwindCPCCellToFaceStencilNewObject::New()`, then passes it to `UpwindCorrFitData`.

**`upwindCPCCellToFaceStencilNewObject::ctor(fvMesh, pureUpwind, minOpposedness, linearCorr)`**

Extends `extendedUpwindCellToFaceStencilNew` and `MeshObject`.  Constructs a `CPCCellToFaceStencil` and passes it to `extendedUpwindCellToFaceStencilNew::ctor`.

**`CPCCellToFaceStencil::ctor(polyMesh)`**

Cell-point-cell connectivity, with a labelList for each face containing all cells connected to owner and neighbour cells.  Globally numbered.

**`extendedUpwindCellToFaceStencilNew::ctor(cellToFaceStencil, pureUpwind, minOpposedness, linearCorr)`**

Calls `transportStencils()` to shift the centred stencil to be upwind biased.  Then does some `mapDistribute` magic.

**`extendedUpwindCellToFaceStencilNew::transportStencils(labelListList faceStencil, minOpposedness, labelListList ownStencil, neiStencil)`**

Populates `labelListList ownStencil`, `neiStencil`.

**`extendedCellToFaceStencil::collectData(mapDistribute, labelListList stencil, volField<Type>, List<List<Type>> stencilFld)`**

Populates `List<List<Type>> stencilFld`.
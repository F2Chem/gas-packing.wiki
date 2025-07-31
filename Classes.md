### Cylinder

Represents a physical cylinder, so has a size, test date, barcode, etc.


### Order

A customer places an order.

### OrderLine

An order can have many OrderLine objects. Each one has a cylinder size, how much to charge to each cylinder and how many. Order and OrderLine objects are created by the sales department. An OrderLine should be flagged to indicate cylinders on a stillage or not.

### FillingSet (formerly CylinderSet)

When it comes to filling cylinders, cylinders on a stillage are connected together in a set, up to five at a time (as there are only five connections on the pipework). A OrderLine may have many FillingSets.

### Filling

A Filling object represents filling a cylinder for an order. It belongs to a Cylinder, and, via a FillingSet, to an OrderLine. It has the weighings, etc.

A FillingSet can have many Filling objects - up to five if on a stillage, but usually one.

### Batch

Product is produced in batches, but a Batch object represents the part of a batch used to fulfil an order. If the same physical batch is used for three orders, three Batch objects are created - but all with the same batch number. A Batch object can have many Filling objects.

### Recycle

Material is removed at various points and pumped to a white cylinder for recycle. This is kind of the reverse of a batch.

A Recycle object represents the part of a white cylinder used to fulfil an order. If the same white cylinder is used for three orders, three Recycle objects are created. A Recycle object can have many Filling objects. Or should it be associated with a FillingSet? Or an OrderLine?

How are white cylinders identified?

---

_Also:_ For a stillages, is there one ID/barcode for the stillage or the individual cylinder? How about test date?


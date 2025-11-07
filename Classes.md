### Weighing

Presents an event; a weight measured on the balance. Has a weight and a timestamp.

This is linked to a table in a different database, running SQL Server, rather than PostgreSQL (which makes testing and off-site development tricky!).



### Cylinder

Represents a physical cylinder, so has a size, test date, barcode, etc.


### Order

A customer places an order.

An order has a status that indicates where we are in the process.
  - Open: Sales department are in the process of creating
  - Closed: sales department have finished creation
  - In progress: It is in the hands of the packager
  - Packed: Package has said it is done, now in hands of QC
  - Passed: QC have passed it
  - Failed: QC have failed it, and more work required by packager
  - Reworked: Package has said it is done, now in hands of QC
  - Finished: Packager has completed all paper work, all done


### OrderLine

An order can have many OrderLine objects. Each one has a cylinder size, cylinder_type, whether to keep a heel or not, how much to charge to each cylinder and how many. Order and OrderLine objects are created by the sales department.


### CylinderSet

If the cylinder type is standard or isotank, there is one filling in a filling set.

If it is TubeTrailer the number of cylinders in the filling set is the number on the TubeTrailerChassis.

If it is stillage and the number of outstanding fillings is less than five, then it is that number. If five or greater, then there are 5 fillings in the set (as there are only five connections on the pipework). 5 should be constant.

An OrderLine may have many CylinderSets.


### Filling

A Filling object represents filling a cylinder for an order. It belongs to a Cylinder, and, via a FillingSet, to an OrderLine. It has the weighings, etc.

A FillingSet can have many Filling objects.


### Stillage

A group of cylinders - like to be two or three CylinderSets. Has its own weights. Does it have a bar code?


### Batch

Product is produced in batches, but a Batch object represents the part of a batch used to fulfil an order. If the same physical batch is used for three orders, three Batch objects are created - but all with the same batch number. A Batch object can have many Filling objects.


### Recycle

Material is removed at various points and pumped to a white cylinder for recycle. This is kind of the reverse of a batch.

A Recycle object represents the part of a white cylinder used to fulfil an order. If the same white cylinder is used for three orders, three Recycle objects are created. A Recycle object can have many Filling objects. Behaves like a Batch object in reverse!



### TubeTrailerChassis (to be implemented)

A cylinder might belong to a TubeTrailerChassis. It has a number of cylinders and a test date.


This image indicates how objects belong to each other. A class at the start of an arrow will have a foreign key to the indicated class (dashed if optional).
<img width="2404" height="1644" alt="Image" src="https://github.com/user-attachments/assets/66965461-20b3-4790-a4a9-98a376fb7abd" />

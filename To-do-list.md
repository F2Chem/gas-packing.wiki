Following from the meeting 14/Jul/25...

<img width="1692" height="3644" alt="Image" src="https://github.com/user-attachments/assets/203dd583-e4e4-4d39-83d8-151bc243f593" />

Create Order Page:
- add cylinder sizes to order page (drop down menu)
- add fill sizes to order page (number input)
- add products to order page (drop down menu)
- add number of cylinders (number input)
- multiple order lines (new class/table)

Show Order Page:
- colour code orders for outstanding/in process/complete/released
- filter table for outstanding/in process/complete/released (and all but released)
- send email upon order completion and upon release (not mentioned at meeting, but they will want!)

Filling Page:
- type in weight of tank at start and end, and again whenever a new batch is used

Heels:
- 4 weighing measurements: tare weight + heel (to be compared with cylinder tare stored in database), weight with connectors, after filling weight, after pulling out weight
- A filling object needs methods to get the heel, the filled amount and the total. Orders need these totalled across the fillings.

Reworked filling
- A filling that is linked to an earlier filling
- Highlight a different colour - and the original

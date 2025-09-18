Unit test coverage of views.py is still only 51%. For urls.py and models.py it is 100%, so that is great!

# Orders


## List orders

Create PDF needs to produce the PDF inside the browser so the user can see it!

## Detail order


## Edit order


## Mark as...


## Mark as packed


## Mark as passed


## Email

Send the link as a clickable link. You will have to send it as HTML, and it probably needs to be tagged as such.

# Order line

# Add new order line

# Filling

## Filling detail  

# Cylinders 

## Create cylinder

## List cylinders

## Edit cylinder

## Show cylinder

Add the test expiry date, i.e., the test date plus five years (use the new constant - even better, a new method in Cylinder that uses the new constant) 

# Batch

This may already be the case - at least to some degree - but...

What we call a batch is really a batch-order. That is, a batch should be created for each order, possibly more than one. That means that several batches could have the same batch number.       
--- fairly sure this is done, but haven't checked

## New batch

## List batches

Also need to aggregate all the batches with the same number. That might be easiest in a second table, but you could also have an extra row after a set of entries with the same batch number and put the total there, or have an extra column, and have a running total for the batch. 

# Recycle

Need to record weight at start and end as we do with the batch, and to ask which recycle number rather than batch number, and get weights if different. This is at least part done.

## list recycle

# Rework

May need to think about how to handle this.

# Permissions

Need to add permissions so only certain people can do certain things. Roles: sales, packing, analysis, manager, admin. Leave for now - as a pain in the neck to test once included. Might even be best if I do that later, as has to integrate with rest of system.



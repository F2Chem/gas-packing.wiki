# Orders


## List orders

## Detail order

## Edit order

## Mark as packed

This page needs additional widgets. I think a text box for the import certificate number, a check box to confirm export certificate applied for, and something else too.


# Order line

# Add new order line


# Filling

## Filling detail  

The table also needs the start weight and the final weight (see below). Some of these are not applicable in some situations.

Remove the edit button. Clicking the button removes the cylinder by the way, so also remove the function in views.py

Step 6: Enter Weight After Pulling Out - You need to include the weight of the connections at this pint for the two target weights

Also need an end weight - that is the weight after the connection is removed. Unless stillage?


# Cylinders 

## Create cylinder

## List cylinders

Use the standard format for date. 12/Sep/25. There should be a filter for it already in template tags.

## Edit cylinder

Back button should take you to cylinder list page

## Show

Add an edit button.

Remove heel.

Use the standard format for date. 

# Batch

This may already be the case - at least to some degree - but...

What we call a batch is really a batch-order. That is, a batch should be created for each order, possibly more than one. That means that several batches could have the same batch number.

## New batch

## List batches

Instead of "Order ID" we want the order's "order number" listed here.

Also need to aggregate all the batches with the same number. That might be easiest in a second table, but you could also have an extra row after a set of entries with the same batch number and put the total there, or have an extra column, and have a running total for the batch. 

# Recycle

Need to record weight at start and end as we do with the batch, and to ask which recycle number rather than batch number, and get weights if different.




# Permissions

Need to add permissions so only certain people can do certain things. Roles: sales, packing, analysis, manager, admin. Leave for now - as a pain in the neck to test once included. Might even be best if I do that later, as has to integrate with rest of system.



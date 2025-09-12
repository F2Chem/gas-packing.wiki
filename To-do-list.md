# Orders


## List orders

Create PDF causes an error "'NoneType' object has no attribute 'barcodeid'" for me.

The filter options would be better on the left with the buttons. And the create PDF button next to the create order button.

## Detail order


## Edit order


## Mark as...


## Mark as packed

This page needs additional widgets. I think a text box for the import certificate number, a check box to confirm export certificate applied for, and something else too. At the moment it has "Packers instructions", which is wrong. But a box for packers comments would be good. The order page has a line for that. Anything filled in in the text box seems to get lost.

If the number filled is not right, put a warning on this page. I think still allow it because there might be situations you can mark it packed when some are outstanding.

## Mark as passed

The comments here seem to disappear too. Not on show order page anywhere.

## Email

Send the link as a clickable link. You will have to send it as HTML, and it probably needs to be tagged as such.

# Order line

# Add new order line

# Filling

Need to check if a previous recycle exists; if not that do not try to set values on it - it generates an error!

I got an error when I changed the batch number saying the number already existed. That might just be because of testing stuff in weird ways, but check what happens when you do a new batch.

The abandon form fails because of the security check. Needs a hidden widget with the CSRF on it. Should be just a copy from another form. My bad!

Step 6: Enter Weight After Pulling Out - You need to include the weight of the connections at this pint for the two target weights

Also need an end weight - that is the weight after the connection is removed. Unless stillage?

The heel removal and connections are the wrong way round. You need to connect the cylinder before the heel can be removed. The order needs to be weigh empty, then weigh with connectors. Compare weight empty with tare to determine heel. If there is a heel, and we are not keeping the heel, pump out the heel at this point. The expected weight here is the tare + weight_with_connected -  weight_empty.

The target weight in steps 5 and 6 do not agree. Not sure which is wrong (target net weight is okay). Should be tare + weight_with_connected -  weight_empty + target_net_weight I think.

## Filling detail  

The heel weight is wrong; that is the empty weight after the heel is removed. Call the first weight the start weight. If a heel is removed, show that as the empty weight.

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

Need to record weight at start and end as we do with the batch, and to ask which recycle number rather than batch number, and get weights if different. This is at least part done.

## list recycle

Are start and end the wrong way round? Something feels wrong.

# Rework

May need to think about how to handle this.

# Permissions

Need to add permissions so only certain people can do certain things. Roles: sales, packing, analysis, manager, admin. Leave for now - as a pain in the neck to test once included. Might even be best if I do that later, as has to integrate with rest of system.



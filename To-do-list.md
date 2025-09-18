Unit test coverage of views.py is still only 51%. For urls.py and models.py it is 100%, so that is great!

# Orders


## List orders

Create PDF needs to produce the PDF inside the browser so the user can see it!

## Detail order


## Edit order


## Mark as...

I think we need to accept this will not be right a first and see what the customer wants once the system is up and running. Having just talked to her, she does not seem to know!

## Mark as packed

The widgets for Import Certificate Number and Export Certificate Applied For? need to go to Mark as Finished. I think I told you wrong on this one! Also they are compulsory.

The analyst's comments need to be on the mark as passed/failed page, not mark as finished.

Also need a further stage, "Dispatched" for when the order has been sent. Likely to be more data to add at this point about the transport company.

## Mark as passed


## Email

Send the link as a clickable link. You will have to send it as HTML, and it probably needs to be tagged as such.

## PDF

Column names overlap.

How will it cope with multiple pages?

# Order line

# Add new order line

# Filling

Need the abandon snippet on each step.

## Filling detail 

I think the "Recycled Weight" is wrong. This is the difference between the start wt and empty wt if applicable plus the difference between the end wt and the pulled wt.

The "empty weight" only needs to be displayed if it has a value.

# Cylinders 

## Create cylinder

## List cylinders

## Edit cylinder

## Show cylinder

Add the test expiry date, i.e., the test date plus five years (use the new constant - even better, a new method in Cylinder that uses the new constant) 

# Batch

There must be different batches for octafluoropropane and perfluorobutane. I am now wondering where the perfluorobutane comes from; I do not think it is the batch tank. We may need to do this in two streams of batches. Leave for now!

This may already be the case - at least to some degree - but...

What we call a batch is really a batch-order. That is, a batch should be created for each order, possibly more than one. That means that several batches could have the same batch number.       
--- fairly sure this is done, but haven't checked. Not done. We maybe need to chat about how to do it.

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



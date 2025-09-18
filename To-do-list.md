Unit test coverage of views.py is still only 51%. For urls.py and models.py it is 100%, so that is great!

# Orders


## List orders

Create PDF needs to produce the PDF inside the browser so the user can see it!

## Detail order


## Edit order


## Mark as...

I think we need to accept this will not be right a first and see what the customer wants once the system is up and running. Having just talked to her, she does not seem to know!

## Mark as packed


## Mark as passed


## Email

Send the link as a clickable link. You will have to send it as HTML, and it probably needs to be tagged as such.

## PDF

Column names overlap.

How will it cope with multiple pages?

# Order line

# Add new order line

# Filling


## Filling detail 


# Cylinders 

## Create cylinder

## List cylinders

## Edit cylinder

## Show cylinder

# Batch

There must be different batches for octafluoropropane and perfluorobutane. I am now wondering where the perfluorobutane comes from; I do not think it is the batch tank. We may need to do this in two streams of batches. Leave for now!

This may already be the case - at least to some degree - but...

What we call a batch is really a batch-order. That is, a batch should be created for each order, possibly more than one. That means that several batches could have the same batch number.       
--- fairly sure this is done, but haven't checked. Not done. We maybe need to chat about how to do it.

## New batch

## List batches

Also need to aggregate all the batches with the same number. That might be easiest in a second table, but you could also have an extra row after a set of entries with the same batch number and put the total there, or have an extra column, and have a running total for the batch. 

# Recycle

## list recycle

# Rework

May need to think about how to handle this.

# Permissions

Need to add permissions so only certain people can do certain things. Roles: sales, packing, analysis, manager, admin. Leave for now - as a pain in the neck to test once included. Might even be best if I do that later, as has to integrate with rest of system.



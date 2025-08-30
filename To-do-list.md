# Orders


# List orders

Add unit tests to check the number of fills and total wt should only count the completed fills
  

# Add new order line


# Detail order


# Filling detail  


# List cylinders 

If an expired cylinder is used, the system must flag that (whether in database or just added) and stop the filling at that point - but tell the user!


# Edit order


# Create cylinder


# New batch


# Filling

*Filling needs to be linked to an Order line, not order

Where it says filling 1 or whatever, add at the end of the line what size cylinder this is and how much we want in it.

Some steps may also need their own target wt 

For steps 5 and 6, also add to the above in brackets the weight we are aiming for, i.e. the tare plus connectors plus the target

Does not count right. I set up two order lines, with 4 and 1 cylinders, and it took me to filling 6! Linking to order line may resolve?

Has to detect if there is a heel (first wt greater than the tare). If there is, and we are not keeping the heel, need to tell user - and make it obvious - and record an extra wt after pump down

Also needs a final wt with connections removed... I think. Leave that for now


# List batches

If there is no end weight, show a dash, not zero

If there is an end weight, also give the wt used (the difference)


# Recycle

*still needs a table for this - copy the Batch class

Also needs the weights of the recycle - but I am not sure when that happens so leave for now!

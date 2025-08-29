# Orders

*I think we need an order number field added to Order. The database has its own internal order, but it will need a number the user adds. Most orders will not use this system, so cannot be automated. It will consist of a letter or so, some digit, a slash and more digits. Just handle as a text field up to 20 chars.


# List orders

The list cylinders and list batches buttons can be removed, users can click the links at the top.

Can the other three button go in a row?

Add order number after customer and target fill number

Remove ID and comments (comments because they could be long and will look a mess!) from page

The number of fills and total wt should only count the completed fills - suggest doing this in the model, and adding unit tests to check
  

# Add new order line

Make the cancel link a button to be consistent


# Detail order

The order number needs to be the new field (the ID is just for the database)

Colour the status

Add packing and QC instructions

Format field name in italics to differetiate from value

For fillings:
* I think tare and heel are still confused for fillings
* Remove time stamps


# Filling detail  

Put in table of three columns: Name, value, timestamp (if applicable)

Put timestame in format 29/Aug/25 0959

Tare wt is wrong - needs to be value from cylinder

Also add the requirement - the fill weight from the order line - at top


# List cylinders 

Listing cylinders needs to flag if any are near to expiring (yellow) or has expired (red) (I think they expire after 5 years, and should not be used if within 6 months). 

If an expired cylinder is used, the system must flag that (whether in database or just added) and stop the filling at that point - but tell the user!

Remove comments from page (not table)


# Edit order

Use table

Put buttons in row

Qc instriction -> QC instruction

Also need to be able to edit order lines!!!


# Create cylinder

*There is a "start date" that is not needed

Put buttons in a row

Make tare and test date compulsory


# New batch

Put blank lines between the two weights and before cancel button


# Filling

*Filling needs to be linked to an Order line, not order

Where it says filling 1 or whatever, add at the end of the line what size cylinder this is and how much we want in it.

Some steps may also need their own target wt 

For steps 5 and 6, also add to the above in brackets the weight we are aiming for, i.e. the tare plus connectors plus the target

Does not count right. I set up two order lines, with 4 and 1 cylinders, and it took me to filling 6! Linking to order line may resolve?

Step 3 - call this "Enter start weight"

Has to detect if there is a heel (first wt greater than the tare). If there is, and we are not keeping the heel, need to tell user - and make it obvious - and record an extra wt after pump down

Also needs a final wt with connections removed... I think. Leave that for now


# List batches

If there is no end weight, show a dash, not zero

If there is an end weight, also give the wt used (the difference)


# Recycle

*still needs a table for this - copy the Batch class

Also needs the weights of the recycle - but I am not sure when that happens so leave for now!

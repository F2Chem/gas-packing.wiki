# Orders


# List orders


# Add new order line


# Detail order


# Filling detail  

The table also needs the start weight and the final weight (see below). Some of these are not applicable in some situations.

Remove the edit button. Clicking the button removes the cylinder by the way, so also remove the function in views.py

Step 6: Enter Weight After Pulling Out - You need to include the weight of the connections at this pint for the two target weights

# List cylinders 


# Edit order


# Create cylinder


# New batch


# Filling

Also need an end weight - that is the weight after the connection is removed. Unless stillage?

# List batches


# Recycle

Still needs a table for this - copy the Batch class. Need to record weight at start and end as we do with the batch, and to ask which recycle number rather than batch number, and get weights if different.

# Mark as packed

This page needs additional widgets. I think a text box for the import certificate number, a check box to confirm export certificate applied for, and something else too.


# Permissions

Need to add permissions so only certain people can do certain things. Roles: sales, packing, analysis, manager, admin. Leave for now - as a pain in the neck to test once included. Might even be best if I do that later, as has to integrate with rest of system.



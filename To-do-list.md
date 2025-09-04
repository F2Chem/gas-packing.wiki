Status colours need to be foreground as well as background to ensure they can all be read.

# Orders

Check that there is a customer and an order number

# List orders

Order the list by ID (i think). At the moment the order can change, which is confusing.

# Add new order line

Ensure everything is filled in (except heel)

# Detail order

I think packing instruction is not getting shown

Needs to send an email when closing an order (has this been done?)

# Filling detail  


# List cylinders 


# Edit order

Add order number

# Create cylinder


# New batch


# Filling

Step 3 needs to be split into two parts because of the heel. Currently if there is a heel and the heel needs to be removed, it just loops back to step 3. We need another step - and calling it 3A is fine as it will often not be required. Need to save in the database both weights, with and without heel. Therefore your calcs need to allow for one to be missing OR have the view fill in both after step 3 if skipping 3a.

Step 5 and 6, put in both the target net weight and target total weight.

In fact, put in the all the details on every fill step (fill number, cylinder size, etc.). Maybe as its own html snippet and an include, so when I decided I want more, it can be easily added.

# List batches


# For Becca
When you filter on the orderlist page by something that has no results, the filter button goes leaving you stuck.

# Recycle

Still needs a table for this - copy the Batch class. Need to record weight at start and end as we do with the batch, and to ask which recycle number rather than batch number, and get weights if different.

# Mark as packed

This page needs additional widgets. I think a text box for the import certificate number, a check box to confirm export certificate applied for, and something else too.


# Permissions

Need to add permissions so only certain people can do certain things. Roles: sales, packing, analysis, manager, admin. Leave for now - as a pain in the neck to test once included. Might even be best if I do that later, as has to integrate with rest of system.



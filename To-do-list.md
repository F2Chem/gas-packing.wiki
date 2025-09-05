App home page (http://localhost:8000/gas_filling/) to redirect to http://localhost:8000/gas_filling/order/



# Orders

The new order created email should be sent when the order is closed, not when the order is created.

The email should have a link to the order details page

I think we need to allow both packer and analyst to add their own comments. That means extra database fields. Put the text fields in when they sign off as packed and released, with no option to edit. Make the packer's optional, but analyst required.

# List orders

Hide the edit button for orders once the status is closed or later

Sort the list by ID, highest first (has someone tried to do this already? looks like it is sorted by status currently)

Remove the column for number of order lines

Total fills column should be x/y where x is the number done and y is the number required (summed across order lines). I suggest a method in the Order class that produces a string.

# Add new order line


# Detail order

Remove edit button once closed

In the table of fillings, add the cylinder tare

# Filling detail  

The table also needs the start weight and the final weight (see below). Some of these are not applicable in some situations.

Also want to calculate (a) how much was taken from the tank (the difference between connection wt and end wt) and (b) how much went to recycle (the difference between start and after heel, plus the difference between end weight and pulled weight). Put these in the list, not table.

Remove the edit button. Clicking the button removes the cylinder by the way, so also remove the function in views.py

Step 6: Enter Weight After Pulling Out - You need to include the weight of the connections at this pint for the two target weights

# List cylinders 


# Edit order


# Create cylinder


# New batch


# Filling

Abandon option needs to be added to each step (see facebook comments)

Step 3a: Re-Enter Start Weight -> Step 3a: Weight after heel removed

Also need an end weight - that is the weight after the connection is removed. Unless stillage?


# List batches


# For Becca
When you filter on the orderlist page by something that has no results, the filter button goes leaving you stuck.

# Recycle

Still needs a table for this - copy the Batch class. Need to record weight at start and end as we do with the batch, and to ask which recycle number rather than batch number, and get weights if different.

# Mark as packed

This page needs additional widgets. I think a text box for the import certificate number, a check box to confirm export certificate applied for, and something else too.


# Permissions

Need to add permissions so only certain people can do certain things. Roles: sales, packing, analysis, manager, admin. Leave for now - as a pain in the neck to test once included. Might even be best if I do that later, as has to integrate with rest of system.



Orders

* The create order page also creates one orderline

* The show order page has an option to add an extra orderline (can be used multiple times to create as many as required). But only before the order is finalised.

* Order has instruction for packaging (currently email comment) and new field instruction for analysis, the latter sent when emailing QC dept

* Tracking the stage an order is at is more complicated...

  - Open: Sales department are in the process of creating
  - In progress: Sales dept have finalised, and it is in the hands of the packager
  - Packed: Package has said it is done, now in hands of QC
  - Passed: QC have passed it
  - Failed: QC have failed it, and more work required by packager
  - Reworked: Package has said it is done, now in hands of QC
  - Finished: Packager has completed all paper work, all done

* Emails to be sent as it moves from each stage. Send to sales and packager every time, also to QC when going to Packed or to Reworked.

* Also need to record the user logged in when it moves from each stage.

* Also, only QC people can move it to Passed or Failed, and they cannot move it to any other stage. If it passes, they need to say what QCS it passed (this is a number).

* To move it to Finished, packager must confirm paperwork is done - cannot submit until checkboxes ticked and numbers added.
  - Export docs done (checkbox)
  - Import docs done (textbox) (this is for the empty container to have been imported into the UK)
  - May be others too!



OrderLine

* Needs a cylinder_type dropdown: Standard/Stillage/Tube-trailer/Isotank 

  - stillage: (1) needs to be weighed at start and end, and (2) can be up to five in a filling set
  - tubetrailer: (1) can be any number of fillings in a set, (2) need to also track the chassis to ensure it has not expired, and (3) weights to be added by hand
  - isotank: (1) weights to be added by hand

* I am now wondering if we want a CylinderType class? Comments? Maybe populated from Python rather than using a table

* Needs a "Keep heel" checkbox

* Needs stillage_initial_weight and stillage_final_weight

* Needs a foreign key to a tube-trailer chassis that can be null.



Filling Page:
- Checkbox to confirm the cylinder value has been checked (this is a prompt to the operator, just do not let the page get submitted until ticked (JavaScript!)




TubeTrailerChassis class/table
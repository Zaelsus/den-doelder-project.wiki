## Monday - 31/05/22:
Group:
* Set up the Sprint Planning for the week and assigned tasks 
* Looked at personal tasks 
* Confirmed site visit with the client 

Nick & Noah:
* Went on a client site visit in the afternoon

Manon: 
Worked on the notes page, updating the styling 

## Tuesday - 01/06/22:
Shirel:
* Updated the order views on the Admin page 
* Set orders to be created from the current day onwards 
* Had issues implementing change to the production line (Edit form)

Manon:
* Was sick but worked on displaying labels for notes on the table and production line selection 
* Looked at list filtering, should be able to apply them to the production line information 

Deji:
* Almost done with the pallet logging updates 
* Should be done by the end of the day, pending reviews 

There is interference between Deji’s and Shirel’s code, due to naming conventions and routing, we will look into that after the meeting to see if a fix can happen. 

Nick & Noah:
* Updated the team with info from the site visit
* Worked on personal work in the evening after returning from the site visit

## Wednesday - 02/06/22
Shirel:
* Worked on updating Admin page to select view and separate and display orders by Cape. 
* Added the option to pick the production line 
* Change the status of an order in the Admin section 
* Change the delete button to “Cancel” 
* Production can no longer see “Done” orders, or orders in different lines 
* Change between production lines 
* Updated the “Status” colours 
* Added logic for adding/viewing the initial and production checks 
* Worked on some small styling fixes. 
* Issues noticed with viewing the Production & Initial checks. 

Deji:
* Worked on fixing the bug with the Order Crud, still in progress but we will be merging the new navigation updates into that branch to help reduce the work required in linking pages. 

Noah:
* Finished the drawings page styling 
* Looking at putting the details on a pop-up/drop down/modal 
* Will look at the navigation styling to fix inconsistencies	

Nick:
* Worked on the relationship logic to have the Location button work, having issues with navigating through multiple tables to pull the location information. 
* Waiting on Robert to respond on if the button should change the pallet storage or identify where the driver can pick up completed pallets. This will determine if a new table for the Truck Drivers can be created early and the location stored there, or if the existing relationships need to be used. 

Manon:
* Worked on Notes 
* Finished business process 
* Absent with reason

AOB:
* Navigation doesn’t highlight the active link and fix minimising (Noah) 
* Fixing ProdCheck/Initial Check Create buttons 
* Nav to specific Hourly Check and Notes need to be sorted (Nick & Manon) 
* Standardise the comments format 
* ERD update 

## Monday - 06/06/22
* Pentacost
* Time Off

## Tuesday - 07/06/22
Shirel:
* 2 Step form working
* Can only have one material selected, looking at multiple materials
* Has the drop down to swap production machines updated to select a machine instead of moving to a separate page to pick
* Working on personal stuff

Nick:
* Worked on the change location button
* Using existing DB information have it changing the location of pallets but once the Truck Driver features have been implemented it will change to pick-up of pallets from the production line.
* Looking at setting up a basic DB for the order and collection location for now, which can be developed upon when the Truck Driver section is being worked on.

Noah:
* Worked on the drawings page styling
* Created a pop-up modal set up for the pallet details to be displayed on screen.

Manon:
* Pausing production now redirects to adding a new note
* Looking at labelling notes, to highlight issue and update to fixed
* Should be ready to merge soon but working on finalising functionality

Deji:
* Worked on Production Check and Initial Check pages
* Fixed the errors with the pages (Creating new checks)
* Working on styling of the check pages

## Wednesday - 08/06/22
Nick:
* Personal working the morning
* Hourly reports working (minor issues with the create, being fixed this morning)

Shirel:
* Personal work in the morning and some of the afternoon
* Got the multiple page order creation form working
* Has some questions about the edit, will be looked at when the stand-up is over
* Merged working code to main with Manon

Manon:
* Worked on the Notes implementation
* They can log the fix to an error, when pausing an order and logging notes
* Merged working code to main with Shirel
* Looking to work on viewing notes as an administrator but having issues picking per order since there’s no active machine over there.

Noah:
* Worked on personal assignments

Deji:
* Worked on styling for Initial and Production Checks
* Disabled the Production Check button if there’s no recorded check on file.

AOB:
* Demo prep for client demo today
* Merging working code and test to make sure it works for demo

## Thursday - 09/06/22
Group:
* Demo Prep in the morning
* Demo with Client and Daan in the afternoon

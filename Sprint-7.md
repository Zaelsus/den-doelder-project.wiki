## Monday - 14/06/22:
Manon:
* Production view of order notes updated to a per order basis 
* Placeholder wording updated 
* Error with the filtering of notes wasn’t an error, seems to be due to the number of notes per order when cycling through production lines 
* Admin view of notes updated to add Edit button and Note which role added the note 


  * Today: 
    * Work on the labelling for pausing orders and mandatory labelling where necessary 
    * Fix the label overwriting for Stoppage and Fix 

Deji:
* Fixed styling issues for the initial check and production check 
* Changing the radio buttons to sliders and testing new radio button sizes 
* Started fixing the forms per Robert’s changes 

Noah:
* Was unwell so didn’t get to do work 
* Plans on catching up today 

Shirel:
* Admin team can now change the order status to In Production after it was completed 
* If it is in Admin Hold but the order was started previously, they can also set it to Production started. Currently working off a completed production check but updating to if an order was started. 
* Limited the material quantities from 0 – 13 
* Start dates can go from current date 
* Production workers only see orders ready to start 
* Order had a production machine set as a String ‘Cape 5’, now it’s changed to a relationship to a new Machine table. This means that migrations need to be updated. 

Nick:
* Driver role added to the code and redirects to the Machine Picking 
* Hourly report  
* Removed Edit button. 
* Picking the Def Id now auto-fills the Extra Info. 
* List of orders on the Admin view updated to be a clickable row, instead of a specific link in a cell. 

To Do:
* Fix the issue with Shirel’s create order code 
* Merge working code with Main and branch off for new updates 

## Tuesday - 15/06/22:
Noah:
* Did personal work and worked on the project assessment document (individual document) 
* Focusing on getting the order list for the truck driver completed by the end of today. 
* Added all tasks to the online sprint planning board

Nick:
* Worked on the Hourly report details 
* Need to link in with Shirel about the routing from picking a machine to bring up the order view and navigate to the Hourly Report, etc. 
* Did work on personal work at the end of the day 

Shirel:
* Added the “Special Order” selection to the order creation 
* Due to logic errors a new machine was added to the table called “none”, the last machine created by the factories will default to none 
* Fixed the bug where an order could be set to “In Production” when no checks were done 
* Working on the automatic status change when the Admin Team finish all their checks 
* Scheduled a meeting with Daan re. the importing of a CSV file details to the database 

Manon:
* Added more labels to the notes 
* When you pause an order it adds a note with the appropriate label for the reason 
* For Error notes, when it is fixed a new note is now created with the “Fix” label and keep the same title as the previous “Error” note 
* Labels are mandatory per notes 
* For pausing for Lunch no notes are added but pauses happens 

Deji:
* Worked on the styling for the Initial and Production Checks 
* Updated the forms to take in the recent feedback, grouping sections into dropdowns, fixing radio button styling  
* Having issues with some validation when it comes to multiple, optional dropdown sections but working on a fix 

## Thursday - 16/06/22
Deji:
* Worked on the log pallets section
* Updated the headings of the options
* Added the “Pallets remaining” field to the page – adding logic to count how many remaining pallets vs what was produced
* Removed the function which auto ends the order when total quantity has been produced
* Having issues implementing the pop-up asking if they want to end the order or continue producing (when they reach/exceed the order quantity)
* Completed the previous day’s task of styling the Production and Initial Check reports

Noah:
* Worked on making wireflows/wireframes for the truck driver views
* Worked on driver functionality plans (labels, status changes, etc.)
* Went to get feedback and had to restart designs for happy/unhappy paths

Nick:
* Worked on routing the views for the Driver page, having issues with the accessibility as additional parameters need to be passed.
* Updated the wiki with all sprint notes to date
* Received a reply from Robert re the site visit and product/material documents

  * TO DO
    * Update Location section to have the option to pick from specific locations instead of manually typing it

Manon:
* Added the “High Priority” tags to error notes and can filter notes by errors, but keeping pending Error notes at the top of the page
* Added “Restart Reason” functionality, where they must note the reason for when an order restarts

Shirel:
* Order status automatically change when all Admin checks and requirements are completed
* Made the Pallet Materials migration, which links to the order and materials for creating the order.
* Started working on the 2-step form for editing an order

## Friday - 17/06/22

* Personal Assignments & Code reviews

## Monday - 20/06/22
Nick:
* Did work on Truck Drivers Routing
* Helped Shirel and Manon with Modals
* Build Truck Driver logic with Noah

Today – Site visit

Manon:
* Worked on Notes implementation
* Implemented Modals
* Updated Business Process Model based off Stephan’s feedback
	
Today:
* Finish notes
* Fix Issues with pausing for break/end of shift & restarting

Noah:
* Made Truck Driver Show page
* Notes Controller updates for the Truck Driver integration
* Made a new method for passing order to the sidebar
* Worked on Truck Driver routing & logic with Nick

 
Shirel:
* Practically finished all assigned tasks
* 2 level form ready
* Modal created for Cancel/Start Order & Changing Machines
* Added logic for Orders being seen by production when Truck Drivers start orders
* Helped Manon and Nick with personal stuff
* Fixed the editQuantity page issue with help from Nick

Today 
* Meeting with Daan for the CSV integration
* Project Assessment work

Deji:
* Log pallets now show quantity to be produced and updates when new pallets are logged
* Save Button changes to Stop button now, needs to be changed to having both Save and Stop button as well as be able to log over the quantity to be produced

AOB
* Reports
  * Originally Deji was working on them and now Noah is working on them
* Den Doelder Plan
  * Who’s going, what to show
* ERD design update
* User Stories
* Presentation	

Setting up the new ERD
* PHPMyAdmin can generate tables and links, but doesn’t show the One to Many, etc, relationship links

Presentation at Den Doelder 
* Do we want to delay the presentation for a week so we can go to the company and do a presentation there – Team in agreement, waiting on the other team

## Tuesday - 21/06/22
Stand-up 21/06/22

Deji:
* Updated the logic that you can add more pallets than needs to be produced on the Prod page, can see the quantity to be produced, the total produced and additional pallets on top
	
* Feedback to the Initial/Prod checks
  * Some sections aren’t clear when they aren’t selected, and the page reloads
  * The Soort/Balk section should be highlighted as a pick one better

Noah:
* Went on the site visit
Did the start/stop/pause logic done for the driver, some minor bugs that still needed cleaning (Fixed by shirel)
Merged some branches to the test branch

Nick
* Went on site visit
* Worked on making the stop button prompts a modal, some issues with display and variable passing but linking in with Manon to fix these

Shirel
* Worked with the team in merging branches.
* Worked with Manon to merge notes and resolved conflicts/made tweaks to blades to incorporate the new.
* Changed the Truck Driver logic to help load pages on their views
* Worked on incorporating Excel files into the database
* Changed logic for Order Status, orders can’t be changed back to Admin Hold anymore due to affecting event listeners. The Disabled Order button now paused orders on the Admin side, so event listeners can correctly work and update to In Production where necessary

Manon:
* Did the Admin Modal	
* Whenever it’s a lunch break or end of shift it doesn’t need a note.
* If you fill in a regular note, but it’s an Issue then you can log a fix for it

AOB:
* Driver status goes from In Progress to No Driver when paused, was this intentional?
* Driver navigation focuses on a specific order

## Wednesday - 22/06/22
Manon:
* Was unwell so couldn’t finish work
* Working on updating the Notes to implement the changes from the on-site feedback 

Deji:
* Wasn’t able to do anything due to meeting conflicts
* Looking into creating the ERD

Nick:
* Worked on the pallet location button integration to the Driver view but needs help with implementing the code logic to the blade. Shirel will be helping with this
* Update the stop button to use a Modal

Noah:
* Worked on the report views
* Of the 4 screens, 3 are working but not finialised.
* Working on finishing the interaction between timestamps, recording time
* Managed to get it to calculate average time

Shirel:
* Finished implementing the CSV files to the project
* Need to adjust the Create/Edit order forms to work with them
  * It automatically picks the material quantities on the system
  * The materials used are automatically 
* Created a new event listener to account for yesterday’s automatic status update, should be working as intended
 
AOB:
* Project is due on Sunday so we should look to have the code packaged
* Business Process needs to be updated to modern view	

## Thursday - 23/06/22
Deji:
* Made changes to the production check forms to match client requirements

Manon:
* Converted the Log Pallets into a modal, had to put a pop-up message when the user exceeds the production quantity since you can’t redirect to the modal normally.
* Updated the notes on the back end, with event listeners and JS to autofill the note titles based off the selected label .

Nick:
* Did work on the Product Location CRUD, has basic crud set up but needs logic to make it not pick existing locations for that pallet
* Need to develop the feature with business logic for the personal features section

Noah:
* Created the Hourly Reports pages and merged the updates to the off-main branch

## Friday - 24/06/22
Nick:
* Worked on the Location change features and have business logic running for it.
  * Needs to fix the URL token issue and also implement the removal/reducing of pallets from a location.

Noah:
* Finalised Reports page.
* Worked on the business process updates.

Shirel:
* Worked on personal assignments.

Manon:
* Fixed the notes in the morning.
* Updated logic for pausing the order, different requirements for different reasons.
* Changed Log Pallets into a Modal.

Deji:
* Updated the Initial/Production Checks as per the client’s information from the demo
* Working on updating the ERD for final submission

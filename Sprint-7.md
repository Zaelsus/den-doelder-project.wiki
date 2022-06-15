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


## Friday - 17/06/22


## Monday - 20/06/22


## Tuesday - 21/06/22


## Wednesday - 22/06/22


## Thursday - 23/06/22


## Friday - 24/06/22

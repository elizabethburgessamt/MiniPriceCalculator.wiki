This is beyond the scope of the original tutorial, but it is necessary for my business.  I need to be able to record a customer's order and track its progress as I complete the work.

Current columns are:
* **Id** - int; unique identifier for this table
* **DateCreated** - datetime; date this entry was created
* **CustomerName** - nVarChar(100); self explanatory
* **isCompleted** - bit; boolean to show if this job is complete
* **DateCompleted** - datetime; date the order was completed.  This allows me to track how long jobs take
* **Quantity** - int; total amount of items in this order
* **Address** - nText; mailing address to customer
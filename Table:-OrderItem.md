This table will store the CartItems with a foreign key to the overall Order.  This will separate different parts of the Order that will have different instructions on how units should be painted.  Current columns are as follows:

* **ID** - int; unique identifier for this table (maybe not necessary in this application?)
* **OrderId** - int; foreign key to [[Order|Table: Order]]
* **ProductId** - int; foreign key to [[Product|Table: Product]]
* **ProductName** - nVarChar(50); name of the product for ease of reference
* **Quantity** - int; number of units for this product
* **Instructions** - nVarChar(MAX); customer's instructions on how they want the units painted
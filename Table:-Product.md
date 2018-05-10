The Product table lists all of the offered services and their respective prices.  The current structure is as follows:

* **ProductID** - INT NOT NULL PRIMARY KEY IDENTITY (this increments an integer starting at 1 for every new entry)
* **Name** - NVARCHAR(100) NOT NULL
* **Description** - NVARCHAR(500) NOT NULL
* **Category** - NVARCHAR(50) NOT NULL
* **Price** - MONEY NOT NULL (the book calls for using DECIMAL(16, 2), but I prefer the formatting of the MONEY type)
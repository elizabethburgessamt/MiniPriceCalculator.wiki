This holds login info for the admins of the site.  I intend to be the only admin in this case, but I wanted practice in making a table that correctly stores passwords (_not_ in plaintext).  I have a stored procedure to add new users and creating a hash based on the desired password and a generated salt, which is also saved here.

Current columns:
* **UserID**- INT IDENTITY(1,1)
* **Username** - NVARCHAR(50) NOT NULL
* **PasswordHash** - NVARCHAR(MAX) NOT NULL
* **Email** - NVARCHAR(100)
* **Salt** - NVARCHAR(50) NOT NULL
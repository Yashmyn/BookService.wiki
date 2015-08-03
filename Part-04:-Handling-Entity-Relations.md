<b>1. Describe how you display SQL queries in the debug console.</b>

Type "this.Database.Log = s => System.Diagnostics.Debug.WriteLine(s);" in the BookServiceContext constructor in the BookServiceContext.cs file. The queries display in the Output view.

<b>2. What method controls if related entities are loaded?</b>

The System.Data.Entity.Include extension method in - in this case - BooksController.cs.

<b>3. What columns are used to create relationships between tables?</b>



<b>4. How does Entity Framework map key relationships? What are the Model object properties?</b>



<b>5. What problems are caused by circular references?</b>


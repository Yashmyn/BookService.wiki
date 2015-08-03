<b>1. What class handles seeding the database?</b>

The Configuration class in Configuration.cs (in Migrations folder) handles seeding of the Authors and Book classes.

<b>2. What method do you use to add initial data?</b>

The Seed method.

<b>3. How do you make sure you don’t add the data twice?</b>

The AddOrUpdate method. It makes sure we don't have that ID, and if we do have it, we update it. Otherwise, we add a new item for that ID.


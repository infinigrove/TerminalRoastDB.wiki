# Welcome to the TerminalRoastDB wiki!

## MySQL terminalroastDB tables and fields

### recipe_master table - Contains the id, name and notes for each recipe.

* id - The recipe id number.  Use this id number to run your recipe.
* name - Name of roast recipe.
* notes - just a place to store some notes about your recipe

### recipe_steps table - Contains the set points and steps for your recipes

* id - Just a unique id number for each record in this table.  This is an auto increment field.
* recipe_id - Keyed index to recipe_master table id field.
* sectionTime - Length of time to run for step in recipe.
* fanSpeed - Fan speed o run for step in recipe.
* targetTemp - Desired temperature for step in recipe.
* seqNum - This determines the sequence order for your recipe.  This must be set to **0** for the first step.  **Additional steps must follow in ascending numerical order with out holes**

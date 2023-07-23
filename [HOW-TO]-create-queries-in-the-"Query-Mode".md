## Description
In short, this is a page, which describes an infromation about "HOW-TO" create and execute queries in the 'Query Mode'.

The picture about main panel is displayed below:

![image](https://user-images.githubusercontent.com/55056139/235347497-6d46cb17-d99e-4214-a684-cfb8a751a7a8.png)

If you want to execute "Query Mode", click on the "Query Mode" button.

After that, "Query Mode" menu is displayed below:

![image](https://user-images.githubusercontent.com/55056139/235348147-fcfa4437-9d97-4221-8642-f1e87de3259c.png)

Query Mode - is a special mode for the advanced users, which have understanding about SQL and Database working.

## Functionality

We have the next parameters:
* File name - is a name of your database. You have to write ONLY database name.
* Query field - is a field, where user is writing SQL Query. 
* Send! - button, which execute the query.

## Features
* If database was not created, that database file should be created automatically (Example: test.db).
* After database creation, you can connect to the database file, using the same name of the database file. Just write the database name in the File name field
* DO NOT use the full name of the database name with the .db format. You have to write ONLY the database name
* If you are using SELECT statement, all data will be saved in the save.txt file
* DO NOT use '*' value in your query. Use 'ALL' value (Example: SELECT ALL FROM TABLE).
* If you are using SELECT queries, data will be saved to the save.txt file. In case, when your save.txt file is exist, app will offer to rewrite your changes in the save.txt file

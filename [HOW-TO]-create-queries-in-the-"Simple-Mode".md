## Description
In short, this is a page, which describes an infromation about "HOW-TO" create and execute queries in the 'Query Mode'.

The picture about main panel is displayed below:

![image](https://github.com/Sralker731/Database_Application/assets/55056139/c9ac612d-bf01-4ad4-8e10-72fabb869ddc)

If you want to execute "Simple Mode" click on the "Simple Mode" button.

After that, "Simple Mode" menu is displayed below:

![image](https://github.com/Sralker731/Database_Application/assets/55056139/d5d2d7e2-b9d4-44eb-a0e1-64c7e33ff97d)

## Functionality
The menu contains the next parameters:
- Database name - name of your database
- Table names - the list of your tables. App will create a tables with ID column as default;
- Indexes - the list of your indexes. App will craete an indexes with ID ASC value as default;

## Features
- If database is not exist, app will create database file automatically;
- Indexes is an optional parameter;
- Tables & Indexes should be inserted in the next form. Example is displayed below in the "Example" field
- The index will be set depending on the passed expression. For example, if you pass tables in the format table1, table2 and indexes in the format index1, index2, then index1 will be "bound" to table1, index2 to table2, and so on.

Example:
Tables: tb1, tb2, tb3
Indexes: index1, index2

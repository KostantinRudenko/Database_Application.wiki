# Description
This is page, that has link with test-cases in an excel-table. I recommend to read the rules to understand test-cases and reproduce bugs right.
## Link
To see the table click [here](https://1drv.ms/x/s!Aj3Nr6adnrTDfL_qvH89OUtn6bw?e=eg6wL4).
Important! Colors:

* Green - positive tests
* Red - negative tests
## Rules and Examples
These are rules about writing database names, queries and ect.
### Database names
Please, do not write database names with any incorect values. All incorect values for this moment:
! @ # $ % ^ & * ( ) / - + * : ; ~ ? . < > , \ | [ ] } { " `

In short, incorect values are all the writing marks without underscore.
Database name can be endless about lenght.
### Table names
The table names must be written with using letters, numbers and underscores. 
### Queries
The queries should be correct. Else the result of bug reproduce will not right. In the examples mark **/** uses like word **or**.
In the test-cases will be said what needs to do for reproducing the bug.
For example: _create table and insert into it some datas_ or _select some datas from the new(or last) database_.

Examples of the lightest queries:
* [Create Table](https://www.sqlite.org/lang_createtable.html): _CREATE TABLE table_name(column_name datatype, column_name datatype, ...);_ 
* [Insert Datas](https://www.sqlite.org/lang_insert.html): _INSERT INTO table_name(column_name, column_name, ...) VALUES (value, "value", ...), (value, "value", ...), (value, "value", ...), ..._;
* [Select Datas](https://www.sqlite.org/lang_select.html): _SELECT */column_name/column_name, column_name, ... FROM table_name_(it isn't important but uses like a filter for datas of the table: _WHERE column_name =/>/< number/"word"/... AND/OR ..._);
* [Drop Table](https://www.sqlite.org/lang_droptable.html): _DROP TABLE table_name_;
## P.S.
Please, do not change the exel-file. It is important for the project.
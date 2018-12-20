![ambsql](https://user-images.githubusercontent.com/29935993/50136208-05269580-02bd-11e9-903b-83f337024a71.PNG)
## For AmbSQL Command Line Interface
* To login to Database<br>
`connect`<br>
* To create new Table<br>
`createtable(<table-name>, <column1-name> , <column2-name>, ....)`
* To enter the values in Table<br>
`insertvalues(<table_name>, <column1-value> , <column2-value>, ...)`
* To show the Table schema<br>
`showtable(<table_name>)`<br>
* To show the Table values<br>
`showvalues(<table_name>)`
* To Update all values of column<br>
`updatevalue(<table_name> , <assignment>)`
* To Update the values of column<br>
`updatevalue(<table_name> , <assignment> , <condition>)(e.g- updateTable(ab, name=jack, age=23))`
* To truncate the Table<br>
`deletetable(<table_name>)`
* To delete row(s) from Table<br>
`deletetable(<table_name> , <condition>)(e.g- deletetable(ab,name==jack))`
* To drop the Table<br>
`droptable(<table_name>)`
* To rename Table Name<br>
`altertable(<old-table_name> , <new-table_name>)`
* To create new User<br>
`createuser(<user_name> , <password>)`
* To delete a User<br>
`deleteuser(<user_name>)`
* To Logout<br>
`logout()`
* To clear the Screen<br>
`clear()`
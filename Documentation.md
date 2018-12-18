![ambsql](https://user-images.githubusercontent.com/29935993/50136208-05269580-02bd-11e9-903b-83f337024a71.PNG)
* To login to Database<br>
`connect`<br>
* To create new Table<br>
`createTable(<table-name>, <column1-name> , <column2-name>, ....)`
* To enter the values in Table<br>
`insertValues(<table_name>, <column1-value> , <column2-value>, ...)`
* To show the Table schema<br>
`showTable(<table_name>)`<br>
* To show the Table values<br>
`showValues(<table_name>)`
* To Update all values of column<br>
`updateValue(<table_name> , <assignment>)`
* To Update the values of column<br>
`updateValue(<table_name> , <assignment> , <condition>)(e.g- updateTable(ab, name=jack, age=23))`
* To truncate the Table<br>
`deleteTable(<table_name>)`
* To delete row(s) from Table<br>
`deleteTable(<table_name> , <condition>)(e.g- deletetable(ab,name==jack))`
* To drop the Table<br>
`dropTable(<table_name>)`
* To rename Table Name<br>
`alterTable(<old-table_name> , <new-table_name>)`
* To create new User<br>
`createUser(<user_name> , <password>)`
* To delete a User<br>
`deleteUser(<user_name>)`
* To Logout<br>
`logout()`
* To clear the Screen<br>
`clear()`
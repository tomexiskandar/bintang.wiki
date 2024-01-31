Bintang is a class, so to start to use it, you have to create your own object out of it.
```
import bintang
bt = bintang.Bintang() # create a Bintang object called bt
print(bt)
# results
{
  "name": null,
  "tables": []
}
```
As you can see, bt object holds a list of table which is empty at this moment. The print(bt) above returns a text presentation about bt instead the real Bintang's object attributes which can be complicated to be represented. So you cannot add a table by just doing bt.tables.append('my new table').
In the background, tables in a Bintang object are made from Table class which is a tabular and dynamic schema by design. So you'll find a lot terms like row, columns, index during the course of this documentation.

Bintang is powered by its lightweight Table object, which is a class that holds other lower level objects, row, column and cell.
Lets create a table so we can see what will change within bt object.
```
bt.create_table('Person')
print(bt)
# results
{
  "name": null,
  "tables": [
    "Person"
  ]
}
```
Now you can see table Person is added in bt object. This tables list will add up whenever you add more tables.

Lets add some data into table Person so we can inspect other objects created in the background.
To access insert function from table Person, first we access the table name from bt (eg. bt['Person']) then access its insert function (eg. .insert()). 
```
bt['Person'].insert((1,"John",35), ("id","name","age"))
bt['Person'].insert([2,"Jane",17], ("id","name","age"))
bt['Person'].insert((3,"Nutmeg","Fishing"), ("id","name","hobby"))
bt['Person'].insert((4,"Maria","Digging"), ("id","name","hobby"))
bt['Person'].insert((5,"Bing","Digging"), ("id","name","hobby"))
```
We can also do insert from bt object for eg. bt.insert(tablename, record, columns). This function actually wraps the insert function belongs to Table and pass the three parameters.

Lets do something else. 
```
print(bt['Person']._Table__columns)    # get column id and name by directly printing the attribute.
# results
{10: id, 11: name, 12: age, 13: hobby} 

# loop through the Bing table rows to view what object the rows are made of.
for idx, row in bt['Person']._Table__rows.items():
    print(idx, row)
# results
0 Row(id:0, cells:{0: Cell(columnid:0, value: 1), 1: Cell(columnid:1, value: John), 2: Cell(columnid:2, value: 35)})
1 Row(id:1, cells:{0: Cell(columnid:0, value: 2), 1: Cell(columnid:1, value: Jane), 2: Cell(columnid:2, value: 17)})
2 Row(id:2, cells:{0: Cell(columnid:0, value: 3), 1: Cell(columnid:1, value: Nutmeg), 3: Cell(columnid:3, value: Fishing)})
3 Row(id:3, cells:{0: Cell(columnid:0, value: 4), 1: Cell(columnid:1, value: Maria), 3: Cell(columnid:3, value: Digging)})
4 Row(id:4, cells:{0: Cell(columnid:0, value: 5), 1: Cell(columnid:1, value: Bing), 3: Cell(columnid:3, value: Digging)})
```
Now you can see column names have been created and maintained (eg. id has been assigned) and cells in each row refers to a columnid. Of course this loop result doesn't look useful for end users as it's just to demonstrate how the internal objects work. You'd better go to [README.md](https://github.com/tomexiskandar/bintang) and use iterrows() function instead.
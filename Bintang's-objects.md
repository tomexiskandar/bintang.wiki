Bintang is a class, so to start to use it, you have to create your own object out of it.
```
import bintang
bt = bintang.Bintang() # create a Bintang object called bt
print(bt)
{
  "name": null,
  "tables": []
}
```
As you can see, bt object holds a list of table which is empty at this moment. The print(bt) above returns a text presentative about bt instead the real Bintang's object attributes which can be complicated to be represented. So you cannot add a table by just doing bt.tables.append('my new table').
In a background, tables in a Bintang object are made from Bing table class which is a tabular and dynamic schema by design. So you'll find a lot terms like row, columnname, index during the course of this documentation.

Bintang is powered by Bing table object, which is a class that holds other lower level objects, row, column and cell.
Lets create a table so we can see what will change within bt object.
```
bt.create_table('Person')
print(bt)
{
  "name": null,
  "tables": [
    "Person"
  ]
}
```
Now you can see table Person is added in bt object. This tables list will add up whenever you add more tables.

Lets add some data into table Person so we can inspect other objects have created in the background.
```
bt['Person'].insert(("id","name","age"),(1,"John",35))
bt['Person'].insert(("id","name","age"),[2,"Jane",17])
bt['Person'].insert(("id","name","hobby"),(3,"Nutmeg","Fishing"))
bt['Person'].insert(("id","name","hobby"),(4,"Maria","Digging"))
bt['Person'].insert(("id","name","hobby"),(5,"Bing","Digging"))

print(bt['Person']._Bing__columns)    # get column id and name by directly printing the attribute 
{0: id, 1: name, 2: age, 3: hobby} 
print(bt['Person'].get_columnnames()) # get a list of column names
['id', 'name', 'age', 'hobby']
```
Now you can see column names have been created and maintained (eg. id has been assigned).
Please note that is a quirky way to access an internal 'private' attribute of a python object.






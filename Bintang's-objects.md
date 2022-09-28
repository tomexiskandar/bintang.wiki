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





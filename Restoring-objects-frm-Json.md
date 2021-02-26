As you now know we can use JSON.stringify and JSON.parse to extract data from a object and use the created json-string to restore an object with that data.
But the restored object will just be of type 'object' and not be of the original class-type. You can proof this with the following code:  
`var before = new Inventory();`  
`var a= before.getItemId();`  
`var str = JSON.stringify(before);`  
`console.log(str); // `  
`var after = JSON.parse(str);`  
`var b= after.getItemId();     //<- error: unknown function`   
 
'after' will be of type 'object' and thus missing all methods from 'Inventory'.  
The reason is that the JSON operations just extract simple-data from objects, but not the type of the data. F.e. for a string-variable, you will only find the name and the value of the variable, but not that its of type string.  

I tried to bypass this problem by design of my data-structures:
* all data that has to be saved need to be a plain object, a simple datatype, an array of those or an even more complex structure of this.  
But no custom-class type or objects with appended functions!
* all operations need either be static methods because I cannot save and rebuild custom class-objects...
* ...or I need to bind the save-data to a newly cosntructed class-object after load (f.e. construct a Inventory and conenct it with the inventory-array in the save data)

This works well until your nested datastructures get more complex.  
F.e. the list entry of the inventory contains just the item-name and the item-count. With the item-name I can lookup in a table that holds the items-description. The item-description is in from of custom-classobjects with static methods to call.  
This means I can store the content of the Inventory but not the state of the Items. I cannot save the charge state of a battery-item.

After some more googling I found a possible way to save and restore complete custom objects:  
* we use the Reviver-parameter of the JSON.parse to customize the parsing process and handle special data in a certain way
* each class needs to override toJson to add special data to the Json-collection, referencing the objects constructor
* each class needs to override static fromJson to call the class constructor if there is one set
* each class needs to register its constructor in a global registry so that fromJson can pull it from there
* we have to be careful that objects are not refering to each other in a way that forms a cyclic reference; this would cause the Json.stringify to fail.


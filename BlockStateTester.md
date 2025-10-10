Here shows the JSON of a BlockStateTester object.

## Structure


## Fields
### **block** or **tag** :String

- if **block** value should be Namespaced identifier of the block 
 
- if **tag** value should be the Namespaced identifier of the block tag
 
### **properties** :List
- can be empty list, element should be [property object](#property-object)
## property object
### **name** :String
- name of the property
### **value** :List
- values of the property, should be String type

## **Example** detect lit blast furnace

```json
{
  "block": "minecraft:blast_furnace",
  "properties": [
    {
      "name": "lit",
      "value": ["true"]
    }
  ]
}
```


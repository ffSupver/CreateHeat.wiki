Here shows the JSON of a Heat Recipe.

## Structure


## Fields
### **type** :String

- should be "createheat:heat" for Minecraft to identify it
 
### **input** :Object
- **tester** :BlockStateTester
 - a [BlockStateTester](./BlockStateTester) object
 
### **output** :BlockState

### **heat** :int
- heat the recipe cost totally

### **min_heat** :int
- min heat to start the recipe

## **Example** turn ice into water recipe

```json
{
  "type": "createheat:heat",
  "input": {
    "tester": {
      "block": "minecraft:ice",
      "properties": []
    }
  },
  "output": {"Name":"minecraft:water"},
  "heat": 100,
  "min_heat": 1
}
```


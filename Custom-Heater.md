Here shows the JSON of a Custom Heater.

Your heater block should be in block tag "custom_boiler_heater" so that it can heat boiler directly.

## Path
{your_namespace}/createheat/heater/your_custom_heater.json

## Structure


## Fields
 
### **block** :Object
- **tester** :BlockStateTester
 - a [BlockStateTester](./BlockStateTester) object
 
### **output** :BlockState

### **heat_per_tick** :int
- heat the heater provide per tick

### **super_heat_count** :int
- super heat count the heater provide

## **Example**
a candle heater works when "candles" is larger than 2 and "lit" is true, providing 1 heat per tick and can't generating super heat.

```json
{
  "block": {
    "tester": {
      "tag": "minecraft:candles",
      "properties": [
        {
          "name": "lit",
          "value": ["true"]
        },
        {
          "name": "candles",
          "value": ["4","3"]
        }
      ]
    }
  },
  "heat_per_tick": 1,
  "super_heat_count": 0
}
```


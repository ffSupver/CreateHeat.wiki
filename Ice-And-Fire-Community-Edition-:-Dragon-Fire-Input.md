Here shows the JSON of a Dragon Type Config for Dragon Fire Input.

Your can make config for new Dragon Type or overwrite original one.
## Path
{your_namespace}/createheat/dragon_heater/your_dragon_type_config.json

## Structure


## Fields
 
### **dragon_type** :String
- the type id of the dragon like "iceandfire:fire"
 
### **heat_per_tick** :String
- a formular to calculate the heat provided by a dragon depending on its growing stage. "stage" will be replace with the growing stage when calculating. For example, "(stage + 1) stage * 2" with be (5+1)*5*2 = 60 per tick for dragon in stage 5
### **super_heat_count** :String
- a formular to calculate the super heat count provided by a dragon depending on its growing stage. Its format the sames as the formular in "heat_per_tick"

## **Example**
The config for fire dragon built into this mod.

```json
{
  "dragon_type": "iceandfire:fire",
  "heat_per_tick": "stage * stage * 2",
  "super_heat_count": "stage"
}
```


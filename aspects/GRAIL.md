# crafting

## level 5

### [[witching tisane]] (beverage)
workstation : [[mirrors]]
skill : [[Sea Stories]] (1)
soul : -
weather: [[rain]] (2)
with (light): [[chalice candle]] 2
with2 (light): 

### [[Beguiling Melody]] (memory)
workstation :
skill : [[Resurgences & Emergences]]
soul : -
memory: [[rain]] (2)
with: 
with2: 

## level 10

### [[pale mummet]] (tool)

required : fabric
#### workstation :
```dataview
table soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot, "grail") and station_type != "desk"
  and station_type != "bed"
  and station_type != "gathered"
sort location
```


#### skill 2
```dataview
table grail, level
from "subjects" or "language"
where file.name = "Pentiments & Precursors" or file.name = "Resurgences & Emergences" or file.name = "Sea Stories" or file.name = "The Great Signs and the Great Scars" or file.name = "Tridesma Hiera"
sort number(grail) desc
```
#### soul 0

#### memory 2
```dataview
table grail, weather, craftable
from "memories"
where grail > 0 
sort number(grail) desc
```

#### with: 

```dataview
table grail, location, craftable
from "things"
where number(grail) >= 2 and (tool or light or beverage or fuel or flower or root or "cooking ingrediant" or sustenance or leaf or pigment)
sort number(grail) desc
```
#### with2: 
```dataview
table grail, location, craftable
from "things"
where number(grail) >= 2 and (light or liquid or remains)
sort number(grail) desc
```

### [[rubywise ruin]] (beverage)

required : flower
#### workstation :
#### skill
```dataview
table grail, level
from "subjects" or "language"
where file.name = "Applebright Euphonies" or file.name = "Desires & Dissolutions" or file.name = "Leaves & Thorns" or file.name = "Orchids & Narcotics"
sort number(grail) desc
```
#### soul 
#### memory
```dataview
table grail, weather, craftable
from "memories"
where number(grail) >= 2 
sort number(grail) desc
```
#### with flower

```dataview
table grail, location, craftable
from "things"
where number(grail)  and flower
sort number(grail) desc
```

#### with2: 

## level 15

### [[flushed mommet]] (tool)

workstation :
skill : [[Furs & Feathers]] 0
soul : -
memory: [[rain]] (2)
with: [[pale mummet]] 4 (requiered)
with2: 

### [[sacrament calicite]] (beverage)

workstation :
skill : [[Sea Stories]] 1
soul : -
memory: [[rain]] (2)
with: [[rubywise ruin]] 4 (requiered)
with2: 

# locked rooms

## method

### assistant 

```dataview
table grail as "value", fee, season
from "assistants"
where grail > 0
sort grail desc
```

### memory 2

```dataview
table grail as "value", weather
from "memories"
where  grail > 0
sort weather, grail desc
```
### soul 0
```dataview
table grail as "value"
from "souls"
where grail > 0
sort grail desc
```
### beverage + sustenance 4+1

```dataview
table grail, beverage, sustenance, location
from "things"
where grail and (beverage or sustenance)
sort number(grail) desc
```

### tool : [[bronze knife]] 1

## list
```dataview
table grail
from "rooms"
where lock = True and grail > 0
sort grail
```
# unread books

## method
workstation : [[desk - eva]]
### skill 2
```dataview
table grail, level
from "subjects" or "language"
where grail > 0 
sort number(grail) desc
```
### soul 0
```dataview
table grail, level
from "souls"
where grail > 0 
sort number(grail) desc
```

### memory 2
```dataview
table grail, weather, craftable
from "memories"
where grail > 0 
sort number(grail) desc
```

### tool/ink 1
```dataview
table grail, tool, ink, location, craftable
from "things"
where grail > 0 and (tool or ink)
sort number(grail) desc
```

## list

```dataview
table grail, language, location
from "books"
where grail > 0 and !read
sort language, number(grail)
```


# memories

```dataview
table grail as "value", weather
from "memories"
where  grail > 0
sort weather, grail desc
```
# souls
```dataview
table grail as "value"
from "souls"
where grail > 0
sort grail desc
```

# things

## beverage / sustenance

``` dataview
table grail, location
from "things"
where grail > 0 and location and (beverage or sustenance or brewable)
sort number(grail) desc
```

## for [[kitchen range - servants]]

``` dataview
table grail, beverage, flower, fuel, root, cooking-ingredient, sustenance, leaf, knife, location
from "things"
where grail > 0 and (beverage or flower or fuel or root or cooking-ingredient or sustenance or leaf or knife)
sort grail desc
```

## others
``` dataview
table grail, tool, ink, light, pigment, location
from "things"
where grail > 0 and location and !(beverage or sustenance or brewable)
sort grail desc
```
# skills
```dataview
table grail, level
from "subjects" or "language"
where grail > 0 and number(level) > 0
sort grail desc
```
# workstation

```dataview
table soul_slot, with, with2, location
from "workstation"
where contains(soul_slot,"grail")
sort grail desc
```

# read books

```dataview
table language, location, memory, subject
from "books"
where grail > 0 and read
sort grail desc
```

# crafting

## level 5

### [[animal bones]]
workstation : [[necropsy table]]
skill : [[Furs & Feathers]] 1
soul : -
memory: [[Fear]] 2
with: [[yeth-hound horns]] 2
with2: 

### [[bisclavret's knot]]
workstation : [[workstation/foundry|foundry]]
skill : 
```dataview
table scale, level
from "subjects"
where file.name = "Coil & Chasm" or file.name = "Furs & Feathers" or file.name = "Hill & Hollow" or file.name = "Horns & Ivories" or file.name = "Path & Pilgrim"  or file.name = "Pentiments & Precursors" or file.name = "Serpents & Venoms"   or file.name = "Wolf Stories"
```
soul : 
```dataview
table scale
from "souls"
where scale
```
memory: 
```dataview
table scale
from "memories"
where scale
```
with: 
with2: 
### [[perhibiate]]
workstation :
skill : 
soul : -
memory: 
with: 
with2: 

### [[savage hymn]]
workstation :
skill : 
soul : -
memory: 
with: 
with2: 

# locked rooms

## method
### assistant : [[miner]] 2 (spring)
### memory : [[Fear]] 2
### soul 1
```dataview
table scale
from "souls"
where scale
sort number(scale)
```
### beverage 2
```dataview
table scale, location, craftable
from "things"
where scale and beverage
sort number(scale) desc
```

### sustenance 3
```dataview
table scale, location, craftable
from "things"
where scale and sustenance
sort number(scale) desc
```
### tool 1
```dataview
table scale
from "things"
where scale and tool
sort number(scale)
```
## list
```dataview
table scale
from "rooms"
where lock = True and scale > 0
sort number(scale)
```

# unread books

## method
### workstation : [[desk - pale]]
```dataview
table soul_slot, with, with2, with3, location
from "workstation"
where contains(station_type,"desk") and contains(soul_slot,"scale")
```
### skill 3
```dataview
table scale, level
from "subjects"
where number(scale) >= 2
sort number(scale)
```
### soul 1
```dataview
table scale, level
from "souls"
where scale 
sort number(scale)
```
### memory 2
```dataview
table scale, weather
from "memories"
where scale > 0
sort weather, scale desc
```
### tool/ink
```dataview
table scale, tool, ink, location, craftable
from "things"
where scale and (tool or ink)
sort language, number(scale)
```
[[serpent style glass]] 1 / ink: [[houndsgall]] 5

## list

```dataview
table scale, language, location, processing
from "books"
where scale > 0 and !read
sort language, number(scale)
```
# assistants
```dataview
table scale, fee, season, assistant_type
from "assistants"
where scale > 0
sort scale desc
```
# memories

```dataview
table scale, weather
from "memories"
where scale > 0
sort weather, scale desc
```

# souls
```dataview
table scale
from "souls"
where scale > 0
sort scale desc
```


# things

## beverage / sustenance

``` dataview
table scale, location
from "things"
where scale > 0 and location and (beverage or sustenance or brewable)
sort number(scale) desc
```

## others
``` dataview
table scale, tool, ink, remains, carcass, location
from "things"
where scale > 0 and location and !(beverage or sustenance or brewable)
sort number(scale) desc
```
# skills
```dataview
table scale, level
from "subjects" or "language"
where scale > 0 and number(level) > 0
```
# workstations
```dataview
table scale, soul_clot, with, with2, with3,location
from "workstation"
where contains(soul_slot,"scale")
sort scale desc
```
# read books
```dataview
table language, location, memory, subject
from "books"
where scale > 0 and read
sort scale desc
```
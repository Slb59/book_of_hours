# crafting

## level 5

### [[savage hymn]]
#### workstation :
```dataview
table nectar, soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"nectar") and station_type != "desk"
  and station_type != "bed"
  and station_type != "gathered"
```

#### skill

```dataview
table nectar, level
from "subjects" or "language"
where file.name = "Drums & Dances"
```
#### soul
#### memory
#### with: 
#### with2: 

### [[tirza's cordials]]
workstation :
skill : 
```dataview
table nectar, level
from "subjects"
where file.name = "Coil & Chasm" or file.name = "Herbs & Infusions" or file.name = "Herbs & Infusions" or file.name = "Spices & Savours" or file.name = "Stone Stories"
```
soul : -
memory: 
with: 
with2: 
### [[yewgall ink]]
#### workstation
```dataview
table nectar, soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"nectar") and station_type != "desk"
  and station_type != "bed"
  and station_type != "gathered"
```
#### skill
```dataview
table nectar, level
from "subjects" or "language"
where file.name = "Inks of Containment" or file.name = "Inks of Power" or file.name = "Inks of Revelation" or file.name = "Insects & Nectars" or file.name = "Leaves & Thorns" or file.name = "Rites of the Roots"
```
#### soul 
```dataview
table nectar, level
from "souls"
where nectar > 0
sort nectar desc
```
memory: [[NECTAR#memory]]
with: 
with2: 

# locked rooms

## method
### assistant : [[Mr Kile]] (wood)  / [[Orchard-keeper]] (autumn) - 2
```dataview
table nectar, fee, assistant_type, season
from "assistants"
where nectar > 0
sort nectar desc
```
### memory 2

```dataview
table nectar as "value", weather, craftable
from "memories"
where nectar > 0
sort weather, nectar desc
```
### soul 1
```dataview
table nectar as "value"
from "souls"
where nectar > 0
sort nectar desc
```
### beverage + sustenance  2+2

``` dataview
table nectar, beverage, sustenance, location
from "things"
where nectar > 0 and (beverage or sustenance or brewable)
sort number(nectar) desc, location desc
```
### additional: 
#### wood (mr kile)
``` dataview
table nectar, location
from "things"
where nectar and wood or made_of_wood
sort number(nectar) desc, location desc
```
### tool 2

``` dataview
table nectar, location
from "things"
where nectar and tool
sort number(nectar) desc, location desc
```

## list
```dataview
table nectar
from "rooms"
where lock = True and nectar > 0
sort nectar desc
```

# unread books

## method
### workstation : [[desk - nonna]]
### skill 4
```dataview
table nectar, level
from "subjects" or "language"
where nectar > 0 and number(level) > 0
```
### soul 1
```dataview
table nectar as "value"
from "souls"
where nectar > 0
sort nectar desc
```
### memory 2
```dataview
table nectar as "value", weather, craftable
from "memories"
where nectar > 0
sort weather, nectar desc
```
### tool /  ink 2

```dataview
table nectar, location, craftable, tool, ink
from "things"
where nectar and (tool or ink)
sort nectar desc
```
## list

```dataview
table nectar, language, location
from "books"
where nectar and !read
sort language, nectar
```
# assistants
```dataview
table nectar, fee, assistant_type
from "assistants"
where nectar > 0
sort nectar desc
```
# memories

```dataview
table nectar as "value", weather, craftable
from "memories"
where nectar > 0
sort weather, nectar desc
```
# soul
```dataview
table nectar as "value"
from "souls"
where nectar > 0
sort nectar desc
```
# things

## beverage / sustenance

``` dataview
table nectar, location
from "things"
where nectar > 0 and (beverage or sustenance or brewable)
sort number(nectar) desc, location desc
```

## others

```dataview
table nectar as "value", tool, ink, beverage, flower, remains, wood,  location
from "things"
where nectar > 0
sort nectar desc
```

# skills
```dataview
table nectar, level
from "subjects" or "language"
where nectar > 0 and number(level) > 0
```

# workstation
```dataview
table soul_slot, with, with2, location
from "workstation"
where contains(soul_slot,"nectar")
```

# read books

```dataview
table language, location, memory, subject
from "books"
where nectar > 0 and read
sort nectar desc
```
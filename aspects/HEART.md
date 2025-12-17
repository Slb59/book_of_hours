
# crafting

```dataview
table file.folder, location, craftable
from "memories" or "things"
where file.name = "Cheerful Ditty" or file.name = "perhibiate" or file.name = "regensburg balm" or file.name = "gideon's soaks" or file.name = "frith weft" or file.name = "thunderskin's paean"
sort craftable desc, file.folder
```

## level 5

### [[Cheerful Ditty]] (memory)
workstation :
skill : 
```dataview
table heart, level
from "subjects"
where file.name = "Drums & Dances" or file.name = "Strings & Songs"
```
soul : -
memory: 
with: 
with2: 

### [[perhibiate]] (ink)
#### workstation :
#### skill 0
```dataview
table heart, level
from "subjects"
where file.name = "Stitching & Binding" or file.name = "Weaving & Knotworking"
```
#### soul : -
#### memory: 
#### with: 
#### with2: 

### [[regensburg balm]] (liquid)
workstation :
skill : [[Edicts Inviolable]] / [[Herbs & Infusions]] / [[Maggephene Mysteries]] / [[Quenchings & Quellings]] / [[Surgeries & Exsanguinations]]
soul : -
memory: 
with: 
with2: 

## level 10

### [[gideon's soaks]] (thing)
used for Crafting January Sanguinary
workstation :
skill : [[Surgeries & Exsanguinations]] 2 / [[Edicts Inviolable]] / [[Herbs & Infusions]] / [[Maggephene Mysteries]] / [[Quenchings & Quellings]] / [[Surgeries & Exsanguinations]]
soul : [[health]] 1
memory: [[Cheerful Ditty]] 2
with: 
with2: 

### [[frith weft]] (thing)
Crafting Swaddled Thunder
workstation : [[dispensary]]
skill 0
```dataview
table heart, level
from "subjects"
where file.name = "Stitching & Binding" or file.name = "Weaving & Knotworking"
```
soul : -
memory: 
with (fabric): 
with2: 

### [[thunderskin's paean]] (memory)

#### used for Crafting [[Swaddled Thunder]]

#### workstation : [[instrument - halloween drum]] (required)

```dataview
table soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot, "heart") and station_type = "instrument"
```

#### skill 5
```dataview
table heart, level
from "subjects"
where file.name = "Drums & Dances" or file.name = "Strings & Songs"
```
#### soul 1
```dataview
table heart, level
from "souls"
where heart
```
#### memory 2
```dataview
table heart, weather, craftable
from "memories"
where heart
sort weather, number(heart) desc
```
#### with: [[health]] 1
#### with2 (memory): [[Cheerful Ditty]] 2 

## level 15

### [[january sanguinary]] (thing)
workstation :
skill :
soul : -
memory: 
with: 
with2: 

### [[Swaddled Thunder]] (thing)

![[swadded thunder processing.canvas]]

workstation :
skill 
[[Drums & Dances]] [[Strings & Songs]] => required [[thunderskin's paean]]
[[Weaving & Knotworking]] [[Quenchings & Quellings]] [[Stitching & Binding]] => required [[frith weft]]

```dataview
table heart, level
from "subjects"
where file.name = "Drums & Dances" or file.name = "Strings & Songs" or file.name = "Weaving & Knotworking" or file.name = "Quenchings & Quellings" or file.name = "Stitching & Binding" 
```

soul 1
```dataview
table heart, level
from "souls"
where heart
```
memory
```dataview
table heart, weather, craftable
from "memories"
where heart
sort weather, number(heart) desc
```
with: 
with2: 


# locked rooms

## method

### assistant 1
```dataview
table heart, fee, assistant_type, season
from "assistants"
where heart > 0
sort heart desc
```
### memory 2

```dataview
table heart, weather, craftable
from "memories"
where heart > 0
sort number(heart) desc, weather
```
### soul 1

```dataview
table heart
from "souls"
where heart > 0
sort heart desc
```
### beverage + sustenance 2++2

``` dataview
table heart, beverage, sustenance, location, craftable
from "things"
where heart > 0 and location and (beverage or sustenance or brewable)
sort number(heart) desc
```
### additional () : -
### tool 1

``` dataview
table heart, location,craftable
from "things"
where heart and tool
sort number(heart) desc
```

## list
```dataview
table heart
from "rooms"
where lock = True and heart > 0
sort number(heart)
```

# unread books

## method
### workstation : 

```dataview
table location
from "workstation"
where contains(soul_slot,"heart") and station_type="desk"
sort heart desc
```

### skill 5 
```dataview
table heart, level
from "subjects" or "language"
where number(heart) >= 2
sort heart desc
```
### soul : [[health]] (1)
### memory: [[Cheerful Ditty]] (2) / [[storm-memory]] 2 / [[satisfaction]] 1 / [[storm]] 4
### tool/ink
: [[kitchen bowls]] 1 / ink: [[houndsgall]] 2

```dataview
table heart, ink, tool, location
from "things"
where heart and (tool or ink)
sort heart desc
```

## list

```dataview
table heart, language, location
from "books"
where heart > 0 and !read
sort heart desc
```

# memories

```dataview
table heart, weather
from "memories"
where heart > 0
sort number(heart) desc, weather
```
# souls

```dataview
table heart
from "souls"
where heart > 0
sort heart desc
```
# things

## beverage / sustenance

``` dataview
table heart, location
from "things"
where heart > 0 and location and (beverage or sustenance or brewable)
sort number(heart) desc
```

## others


``` dataview
table heart, tool, ink, candle, sound, location
from "things"
where heart > 0 and location and !(beverage or sustenance or brewable)
sort number(heart) desc
```
# skills
```dataview
table heart, level
from "subjects" or "language"
where heart > 0 and number(level)>0
```
# workstations

## beds

```dataview
table soul_slot, location
from "workstation"
where contains(soul_slot,"heart") and station_type ="bed"
sort station_type
```

## gathered

```dataview
table soul_slot, skill_slot, with, location
from "workstation"
where contains(soul_slot,"heart") and station_type = "gathered"
sort station_type
```

## desks

```dataview
table soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"heart") and station_type = "desk"
sort station_type
```

## others

```dataview
table station_type, soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"heart") and station_type != "bed" and station_type != "gathered" and station_type != "desk"
sort station_type
```

# read books

```dataview
table language, location, memory, subject
from "books"
where heart > 0 and read
sort heart desc
```
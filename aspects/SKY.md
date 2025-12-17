
# crafting
## level 5

### [[stargall ink]]
#### workstation : [[telescope]]
#### skill 4
```dataview
table sky , level
from "subjects" or "language"
where number(sky) >= 2
sort sky desc
```
#### soul 0
```dataview
table sky as "value"
from "souls"
where sky > 0
sort sky desc
```
#### memory 2

```dataview
table sky as "value", weather, craftable
from "memories"
where sky > 0
sort weather, sky desc
```
#### with: 
#### with2: 

### [[Confounding Parable]]
workstation :
skill : 
soul : -
memory: 
with: 
with2: 
### [[dearday lens]]
workstation :
skill : 
soul : -
memory: [[storm-memory]] 2 / weather: [[sunny]] 2
with: 
with2: 

###  [[awaked feather]]
workstation : [[desk - reading room]]
skill : [[Purifications & Exaltations]] (2) / [[Sights & Sensations]] (2) / [[Furs & Feathers]] 2
soul : -
memory: [[Confounding Parable]] (2) / [[storm]] (2)
with: [[baron silent's astrolab]] (1)
with2: -

### [[torgue's cleansing]]
workstation :
skill : 
soul : -
memory: 
with: 
with2: 
### [[wistful air]]
workstation : [[telescope]]
skill : [[Sky Stories]] 2
soul : -
memory:  / weather: [[sunny]] 2
with: [[baron silent's astrolab]] 1
with2: 

## level 10

### Ascendant Harmony 
workstation : [[piano]]
required : instrument
used for crafting [[didumos]]
skill :  [[Furs & Feathers]] 2
[[Applebright Euphonies]] [[Bells & Brazieries]] [[Purifications & Exaltations]] [[Sky Stories]] [[Strings & Songs]]
soul : -
memory: [[Confounding Parable]] 2
with: [[wistful air]] 2
with2: 

### [[gervinite]]
workstation :
skill : [[Glaziery & Lightsmithing]]

soul : -
memory: 
with: 
with2: 

### [[ichor auroral]]
workstation :
skill : 
[[Sights & Sensations]] [[Watchman's Paradoxes]] => required light
[[Glassblowing & Vesselcrafting]] => required glass
soul : -
memory: 
with: 
with2: 

### [[living relic]]
workstation :
skill : [[Stitching & Binding]] => required egg
soul : -
memory: 
with: 
with2: 

### [[mazarine fife]]
useful for crafting Ascendant Harmony, Didumos, and Wind-in-Waiting
#### workstation

```dataview
table soul_slot, with, with2, with3
from "workstation"
where  contains(soul_slot,"sky") 
and (contains(with,"wood") or contains(with2,"wood") or contains(with3,"wood") )
sort file.name
```
#### skill 2

 [[Ouranoscopy]] [[Sacra Limiae]] [[Sacra Solis Invicti]] => requiered wood

```dataview
table sky , level
from "subjects" or "language"
where  file.name = "Ouranoscopy" or file.name = "Sacra Limiae" or file.name = "Sacra Solis Invicti"
sort sky desc
```
#### soul 0
```dataview
table sky as "value"
from "souls"
where sky > 0
sort sky desc
```
#### memory: 
#### with: 
#### with2: 

### [[Orichalcum Wire]]
required: metal
#### workstation
```dataview
table soul_slot, with, with2, with3
from "workstation"
where  contains(soul_slot,"sky") 
and (contains(with,"metal") or contains(with2,"metal") or contains(with3,"metal") )
sort file.name
```
#### skill : 
#### soul : -
#### memory: 
#### with: 
#### with2: 

### [[xanthotic essence]]


# locked rooms

## method
### assistant 
```dataview
table sky, fee, season, additionnal
from "assistants"
where sky > 0
sort sky desc
```
### memory : [[Confounding Parable]] (2)  / weather: [[storm]] (4) / [[gale]] (3) / [[snow]] 3 / [[sunny]] 2 / [[hail]] 3
```dataview
table sky as "value", weather, craftable
from "memories"
where sky > 0
sort weather, sky desc
```
### soul  0
```dataview
table sky as "value"
from "souls"
where sky > 0
sort sky desc
```
### beverage + sustenance 1+0
``` dataview
table sky, beverage, sustenance, location, craftable
from "things"
where sky and (beverage or sustenance or brewable)
sort number(sky) desc
```

### additional (wood) : 

### tool  1
``` dataview
table sky, location
from "things"
where sky and tool
sort number(sky) desc
```

## list

```dataview
table sky
from "rooms"
where sky > 0 and lock = True
sort number(sky)
```

# unread books
## method
### workstation

```dataview
table soul_slot, location
from "workstation"
where contains(soul_slot,"sky") and station_type="desk"
sort sky desc
```
### skill 4
```dataview
table sky, level
from "subjects" or "language"
where number(sky) >= 2
sort sky desc
```
### soul 0
```dataview
table sky as "value"
from "souls"
where sky > 0
sort sky desc
```
### memory 2

```dataview
table sky, weather, craftable
from "memories"
where sky > 0
sort weather, sky desc
```
### tool/ink 2
``` dataview
table sky, tool, ink, location, craftable
from "things"
where sky and (tool or ink)
sort number(sky) desc
```

## list

```dataview
table sky, language, location
from "books"
where sky > 0 and !read
sort language, number(sky)
```
# assistants
```dataview
table sky, fee, season
from "assistants"
where sky > 0
sort sky desc
```
# memories

```dataview
table sky as "value", weather, craftable
from "memories"
where sky > 0
sort weather, sky desc
```
# soul
```dataview
table sky as "value"
from "souls"
where sky > 0
sort sky desc
```

# things

## beverage / sustenance

``` dataview
table sky, location
from "things"
where sky > 0 and location and (beverage or sustenance or brewable)
sort number(sky) desc
```

## others
```dataview
table sky as "value", tool, ink, wood, fuel, location
from "things"
where sky > 0 and !(beverage or sustenance or brewable)
sort sky desc, location
```

# skills
```dataview
table sky , level
from "subjects" or "language"
where sky > 0 and number(level) > 0
sort sky desc
```

# workstations

```dataview
table soul_slot, with, with2, location
from "workstation"
where contains(soul_slot,"sky")
```

# read books

```dataview
table sky, language, location, memory, subject
from "books"
where sky > 0 and read = True
sort sky desc
```
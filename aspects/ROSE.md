# crafting

## level 5

### [[Confounding Parable]]
workstation :
skill : 
```dataview
table rose, level
from "subjects"
where file.name = "Preliminal Meter" or file.name = "Sky Stories"
sort rose desc
```
soul : -
memory: 
with: 
with2: 

### [[salt sign]]
workstation :
skill : 

```dataview
table rose, level
from "subjects"
where file.name = "Inks of Power" or file.name = "Path & Pilgrim" or file.name = "Pearl & Tide" or file.name = "Sand Stories"
sort rose desc
```

soul : -
memory: 
with: 
with2: 

## level 10

### Enduring Reflection

use for : Persistent memory, crafting Horizon-Sight

workstation : [[shrine - saint januarius]]
skill : 
```dataview
table rose, level
from "subjects"
where file.name = "Preliminal Meter" or file.name = "Path & Pilgrim" or file.name = "Pearl & Tide" or file.name = "Sky Stories"
sort rose desc
```
soul :
```dataview
table rose, level
from "souls"
where rose
sort rose desc
```

memory: 
```dataview
table rose, weather, craftable
from "memories"
where rose
sort rose desc
```

with: [[aglaophotis-scented candle]] 2
with2: 
Requirement (memory)

### [[ichor auroral]]

workstation:

skill:

```dataview
table rose, level
from "subjects"
where file.name = "Auroral Contemplations" or file.name = "Sand Stories" or file.name = "Inks of Power"
sort rose desc
```

# locked rooms

## method

### assistant 1

[[reverend thimothy]] (candle) 0

```dataview
table rose as "value", fee, assistant_type, season
from "assistants"
where rose > 0
sort rose desc
```
### memory 2


```dataview
table rose, weather
from "memories"
where rose > 0
sort rose desc
```


### soul 2

```dataview
table rose, level
from "souls"
where rose > 0
sort rose desc
```

### beverage + sustenance 2+ 2
```dataview
table rose, location, craftable, sustenance, beverage
from "things"
where rose and (sustenance or beverage)
sort number(rose) desc
```

### additional
[[aglaophotis-scented candle]]  2

### tool 1
```dataview
table rose, location, craftable
from "things"
where rose and tool
sort number(rose) desc
```

## list
```dataview
table rose
from "rooms"
where lock = True and rose > 0
sort rose desc
```

# unread books

## method
workstation : 
### skill 3

```dataview
table rose, level
from "subjects" or "language"
where rose
sort rose desc
```


### soul 2

```dataview
table rose, level
from "souls"
where rose > 0
sort rose desc
```
### memory 2

```dataview
table rose, weather
from "memories"
where rose > 0
sort rose desc
```

### tool/ ink 1

```dataview
table rose, tool, ink, location
from "things"
where rose > 0 and (tool or ink)
sort number(rose) desc
```


## list

```dataview
table rose, language, location
from "books"
where rose > 0
sort language, rose desc
```

# memories

```dataview
table rose, weather, craftable
from "memories"
where rose > 0
sort weather, rose desc
```

# souls
```dataview
table rose
from "souls"
where rose > 0
sort rose desc
```

# things

## beverage / sustenance

``` dataview
table rose, location
from "things"
where rose > 0 and location and (beverage or sustenance or brewable)
sort number(rose) desc
```

## others
```dataview
table rose as "value", tool, ink, sound, mark, light, fuel, pigment, lens, wood, location
from "things"
where rose > 0
sort rose desc
```

# skills
```dataview
table rose, level
from "subjects"  or "language"
where rose and number(level) > 0
```

# workstation
```dataview
table rose, soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"rose")
```

# read books

```dataview
table language, location, memory, subject
from "02-Jeux video/Book of hours/boh-202510/books"
where rose > 0 and read
sort rose desc
```
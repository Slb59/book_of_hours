# curse
## shell-crossed
workstation : [[long tower - solomon's quarters]]
soul : [[wist]] 1
memory: [[sunny]] 2
skill: [[Auroral Contemplations]] 2
beverage: [[isle water (glass)]]

# crafting

## level 5

### [[eigengrau]]
workstation : [[mirrors]]
skill : [[Auroral Contemplations]] 2
soul : [[wist]] 1
memory: / weather : [[sunny]] 2
with: 
```dataview
table lantern, location, craftable
from "things"
where lantern and light
sort number(lantern) desc
```
with2: 


### [[tanglebrag]]
workstation : [[mirrors]]
skill : [[Watchman's Paradoxes]]
soul : [[wist]]
memory: / weather : [[sunny]] 2
with: 
with2: 
### [[refulgin]]
workstation : [[solar altar]]
skill : [[Purifications & Exaltations]] (1) 
soul : [[wist]](1)
memory: [[foresight]] (1)
with: [[aglaophotis-scented candle]] (2)
with2: -

### [[dearday lens]]
#### workstation

```dataview
table lantern, soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"lantern")
```
#### skill 1

```dataview
table lantern, level
from "subjects" or "language"
where file.name = "disciplines of the scar" or file.name = "Glassblowing & Vesselcrafting" or file.name = "Glaziery & Lightsmithing" or file.name = "Pyroglyphics"
sort number(lantern) desc
```

#### soul 1
```dataview
table lantern
from "souls"
where lantern > 0
sort lantern desc
```
#### memory 2

```dataview
table lantern, weather
from "memories"
where lantern > 0
sort lantern desc, weather
```
#### with: 1
```dataview
table lantern, location, craftable
from "things"
where lantern and tool
sort number(lantern) desc
```
#### with2: 
## level 10

### [[ichor vitrious]]

### old moment

### [[xanthotic essence]]

requirement : liquid
workstation : [[solar altar]]
skill : [[Auroral Contemplations]] 2
soul : [[wist]](1)
memory: [[foresight]] (1)
with: [[aglaophotis-scented candle]] (2)
with2: [[ichor auroral]] (4)

# locked rooms

## method
assistant : [[reverend thimothy]] 2 (candle)
memory : / weather: [[sunny]] 2
### soul
```dataview
table lantern
from "souls"
where lantern > 0
sort lantern desc
```
### beverage

```dataview
table lantern, sustenance, beverage, location
from "things"
where lantern and (sustenance or beverage)
sort number(lantern) desc
```
### additional
#### candle

```dataview
table lantern, location, craftable
from "things"
where lantern and candle
sort number(lantern) desc
```

### tool
```dataview
table lantern, location
from "things"
where lantern and tool
```

## list

```dataview
table lantern
from "rooms"
where lock = True and lantern > 0
sort lantern
```

# unread books

## method
### workstation

```dataview
table location, soul_slot, with, with2, with3
from "workstation"
where contains(soul_slot,"lantern") and contains(station_type, "desk")
sort number(lantern) desc
```
### skill 2
```dataview
table lantern, level
from "subjects" or "language"
where lantern > 0 and number(level) >0
sort number(lantern) desc
```
### soul 1
```dataview
table lantern
from "souls"
where lantern > 0
sort lantern desc
```
### memory 2

```dataview
table lantern, weather
from "memories"
where lantern > 0
sort lantern desc, weather
```
### tool or ink 2

```dataview
table lantern, tool, ink, location
from "things"
where lantern and (tool or ink)
sort lantern desc
```

## list

```dataview
table lantern, language, subject, location
from "books"
where lantern > 0 and !read
sort language, number(lantern)
```
# assistants
```dataview
table lantern as "value", fee, assistant_type, season
from "assistants"
where lantern > 0
sort lantern desc
```
# memories

```dataview
table lantern, weather
from "memories"
where lantern > 0
sort lantern desc, weather
```
# soul
```dataview
table lantern
from "souls"
where lantern > 0
sort lantern desc
```

# things

## beverage / sustenance

``` dataview
table lantern, location
from "things"
where lantern > 0 and (beverage or sustenance or brewable)
sort number(lantern) desc, location
```

## others

```dataview
table lantern as "value", tool, ink, candle, light, fuel, glass, pigment, location
from "things"
where lantern > 0 and location and !(beverage or sustenance or brewable)
sort lantern desc
```
# skills
```dataview
table lantern, level
from "subjects" or "language"
where lantern > 0 and number(level) >0
sort number(lantern) desc
```

# workstation
```dataview
table lantern, soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"lantern")
```

# read books

```dataview
table language, location, memory, subject
from "02-Jeux video/Book of hours/boh-202510/books"
where lantern > 0 and read
sort lantern desc
```
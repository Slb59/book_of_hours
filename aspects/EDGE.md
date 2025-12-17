
# crafting

## level 5
### [[torgue's cleansing]] (memory)
workstation : [[pratic garden]]
skill : [[Auroral Contemplations]] (1)
soul : [[mettle]] (1)
memory: [[hail]] (3)
with: 
with2:

### [[labhitic tincture]] (thing)
workstation : [[pratic garden]]
skill : [[Sickle & Eclipse]] 2
soul : [[mettle]] (1)
memory: [[hail]] (3)
with: 
with2:

## level 10

### [[perinculate]] (ink)
required : leaf
workstation : [[pratic garden]]
skill : [[Sickle & Eclipse]] 2 [[Edicts Martial]] [[disciplines of the scar]]
soul : [[mettle]] (1)
memory: [[hail]] (3)
with: 
with2: 

### [[winning move]] (memory)
workstation : [[workstation/foundry|foundry]]
skill : [[Auroral Contemplations]] [[disciplines of the hammer]] [[Meniscate Reflections]] [[Ragged Crossroads]] [[Sharps]]
soul : [[mettle]] (1)
memory: [[hail]] (3)
with(glass, metal, stone): 
with2: 

## level 15

### [[invicible audacity]] (memory)

### [[serpent milk]] (beverage)

# locked rooms

## method

### assistant
[[Mr Kile]] (wood)

```dataview
table edge, fee, assistant_type, season
from "assistants"
where edge > 0
sort edge desc
```
### memory 2
```dataview
table edge, weather, craftable
from "memories"
where edge > 0
sort edge desc
```
### soul 1

```dataview
table edge, level
from "souls"
where edge > 0
sort edge desc
```
### beverage + sustenance 2+2
```dataview
table edge, beverage, sustenance, location, craftable
from "things"
where edge > 0 and (beverage or sustenance)
sort edge desc
```
### additional for Mr Kile (wood)

```dataview
table edge, location, craftable
from "things"
where edge > 0 and wood
sort edge desc
```
### tool 1

```dataview
table edge, location, craftable
from "things"
where edge > 0 and tool
sort edge desc
```

## list
```dataview
table edge
from "rooms"
where lock = True and edge > 0
sort edge desc
```

# unread books

## method
### workstation : [[desk - eva]]
### skill 2
```dataview
table edge, level
from "subjects" or "language"
where number(edge) >= 2
sort number(edge) desc
```
### soul : [[mettle]] 1
### memory 2

```dataview
table edge, weather, craftable
from "memories"
where edge > 0
sort weather, edge desc
```
### tool/ink 1

```dataview
table edge, tool, ink, location, craftable
from "things"
where edge and (tool or ink)
sort edge desc
```

## list

```dataview
table edge, language, location
from "books"
where edge > 0 and !read
sort number(edge), language
```

# memories

```dataview
table edge as "value", weather
from "memories"
where edge > 0
sort weather, edge desc
```

# souls
```dataview
table edge as "value"
from "souls"
where edge > 0
sort edge desc
```


# things

## beverage / sustenance

``` dataview
table edge, location
from "things"
where edge > 0 and location and (beverage or sustenance or brewable)
sort number(edge) desc
```

## for [[workstation/foundry|foundry]]

``` dataview
table edge as "value", glass, metal, stone, liquid, fuel, location, craftable
from "things"
where edge > 0 and (glass or metal or stone or liquid or fuel)
sort number(edge) desc
```

## others
``` dataview
table edge as "value", tool, ink, wood, location
from "things"
where edge > 0 and location and !(beverage or sustenance or brewable)
sort number(edge) desc
```
# skills
```dataview
table edge, level
from "subjects" or "language"
where edge > 0 and number(level) > 0
```
# workstations
```dataview
table soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"edge")
sort edge desc
```
# read books
```dataview
table language, location, memory, subject
from "books"
where edge > 0 and read
sort edge desc
```
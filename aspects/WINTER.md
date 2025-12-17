# crafting
## level 5
### [[eigengrau]]
workstation :
skill : 
soul : -
memory: 
with: 
with2: 
### [[yewgall ink]]
workstation :
skill : 
soul : -
memory: 
with: 
with2: 
### [[Bittersweet Certainty]] (5)
workstation : [[desk - eva]]
skill : [[Rhyme & Remembrance]] 2 
soul : [[wist]] 2
memory:  [[hindsight]] 2
with: -
with2: -

## level 10
### [[essential periost]] (10)
workstation : [[examination room]]
skill : [[Rhyme & Remembrance]] 2 
soul : [[wist]] 2
memory:  [[hindsight]] 2
with: [[essential periost]]
with2: -
# locked rooms

## method

### assistant 2
```dataview
table winter, fee, assistant_type, season, additionnal
from "assistants"
where winter > 0
sort winter desc
```
### memory 2

```dataview
table winter, weather, craftable
from "memories"
where winter > 0
sort weather, winter desc
```
### soul 2
```dataview
table winter as "value"
from "souls"
where winter > 0
sort winter desc
```
### beverage + sustenance 1+1

``` dataview
table winter, location, beverage, sustenance, craftable
from "things"
where winter > 0 and (beverage or sustenance or brewable)
sort number(winter) desc
```
### additional

#### wood (mr kile)
``` dataview
table winter, location
from "things"
where winter and (wood or made_of_wood)
sort number(winter) desc
```
### tool 1

``` dataview
table winter, location
from "things"
where winter > 0 and tool
sort number(winter) desc
```

## list
```dataview
table winter
from "rooms"
where winter > 0 and lock = True
sort number(winter)
```
# unread books

## method
### workstation 

```dataview
table soul_slot,with,with2,with3, location
from "workstation"
where station_type="desk" and contains(soul_slot, "winter")
sort number(winter) desc
```
### skill 4
```dataview
table winter, level
from "subjects" or "language"
where number(winter) >= 2 
sort number(winter) desc
```
### soul 2
```dataview
table winter, level
from "souls"
where number(winter)
sort number(winter) desc
```
### memory: / weather 2

```dataview
table winter, weather, craftable
from "memories"
where winter > 0
sort weather, winter desc
```

### tool / ink 1

```dataview
table winter, tool, ink, location, craftable
from "things"
where winter and (tool or ink) 
sort number(winter) desc
```

## list

```dataview
table winter, language, location
from "books"
where winter > 0 and !read
sort language, number(winter)
```


# assistants
```dataview
table winter as "value", fee, assistant_type, season
from "assistants"
where winter > 0
sort winter desc
```
# memories

```dataview
table winter, weather, craftable
from "memories"
where winter > 0
sort weather, winter desc
```
# soul
```dataview
table winter as "value"
from "souls"
where winter > 0
sort winter desc
```
# things

## beverage / sustenance

``` dataview
table winter, location
from "things"
where winter > 0 and location and (beverage or sustenance or brewable)
sort number(winter) desc
```

## others
```dataview
table winter as "value", ink, tool, beverage, carcass, remains, location
from "things"
where winter > 0 and location
sort winter desc
```
# skills
```dataview
table winter, level
from "subjects" or "language"
where winter > 0 and number(level)>0
sort winter desc
```

# workstations
```dataview
table winter as "value", location
from "workstation"
where contains(soul_slot,"winter")
sort winter desc
```

# read books
```dataview
table location, memory, subject
from "books"
where winter > 0 and read
sort winter
```
# crafting

## list

```dataview
table craftable, location, required, file.folder
from "things" or "memories"
where contains(craftable,[[MOON#level 5]]) or contains(craftable,[[MOON#level 10]]) or  contains(craftable,[[MOON#level 15]])
sort file.name
```

## level 5

### [[catwink]] (ink)
#### workstation

```dataview
table soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"moon") and station_type != "bed" and station_type != "desk" and station_type != "gathered"
```

#### skill 
```dataview
table moon, level
from "subjects" or "language"
where contains(crafting,[[catwink]])
sort moon desc, level desc
```
#### soul
```dataview
table moon, level
from "souls"
where moon > 0
sort moon desc
```

#### memory:  / weather
```dataview
table moon, level, weather
from "memories"
where moon
sort number(moon) desc
```

#### with: 
```dataview
table moon, location
from "things"
where moon and (blank or wood or pigment or tool or lens)
```
with2: 
```dataview
table moon, location
from "things"
where moon and (liquid or remains)
sort number(moon) desc, location
```

### [[Confounding Parable]] (memory)
workstation :
skill : 
```dataview
table moon, level
from "subjects"
where contains(crafting,[[Confounding Parable]])
sort moon desc, level desc
```
soul : -
memory: 
with: 
with2: 
### [[eigengrau]] (beverage)
workstation :
skill : 
```dataview
table moon, level
from "subjects"
where contains(crafting,[[eigengrau]])
sort moon desc, level desc
```
soul : -
memory: 
with: 
with2: 
### [[Bittersweet Certainty]] (memory)
workstation : [[telescope]]
skill 
```dataview
table moon, level
from "subjects"
where contains(crafting,[[Bittersweet Certainty]])
sort moon desc, level desc
```
soul : [[trist]](1)
memory: [[Confounding Parable]] (2)
with: [[salt]] (1)
with2: [[lunar globe]] (1)

### [[midnight mark]] (mark)
workstation :
skill : 
```dataview
table moon, level
from "subjects"
where contains(crafting,[[midnight mark]])
sort moon desc, level desc
```
soul : -
memory: 
with: 
with2: 
### [[old wound]] (memory)
workstation :
skill : 
```dataview
table moon, level
from "subjects"
where contains(crafting,[[old wound]])
sort moon desc, level desc
```
soul : -
memory: 
with: 
with2: 

### [[salt sign]] (mark)
workstation : [[telescope]]
skill :
```dataview
table moon, level
from "subjects"
where contains(crafting,[[salt sign]])
sort moon desc, level desc
```
soul : [[trist]] 1
memory: [[Confounding Parable]] 2
with: [[lunar globe]] 1
with2:  [[Clouds]] 1

## level 10

### [[asimel]] (ink)

#### required: lens 2

##### skill 1
```dataview
table moon, level
from "subjects"
where file.name = "Ouranoscopy"
sort moon desc, level desc
```

##### workstation
```dataview
table soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"moon") and (contains(with,"lens") or contains(with2,"lens") or contains(with3,"lens"))
```
##### with 0

```dataview
table moon, location, craftable
from "things"
where lens and (forge or moon or rose or sky)
```

##### with2 1

```dataview
table moon, location, craftable
from "things" or "memories" or "souls"
where (lens or tool or soul) and (forge or moon or rose or sky)
```

#### required: ink 5

##### skill 3

```dataview
table moon, level
from "subjects"
where file.name = "Pearl & Tide" or file.name = "Putrefactions & Calcinations" or file.name = "Sea Stories"
sort moon desc, level desc
```
##### workstation

```dataview
table soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"moon") and (contains(with,"ink") or contains(with2,"ink") or contains(with3,"ink"))
```

##### with 2

```dataview
table moon
from "things"
where moon and (ink or tool)
```

#### soul 1

```dataview
table moon
from "souls"
where moon > 0
sort moon
```
#### memory 2

```dataview
table moon, level, weather
from "memories"
where number(moon)
sort weather, number(moon) desc
```


### [[chimeric larva]] (beast)
workstation :
skill : 
```dataview
table moon, level
from "subjects"
where contains(crafting,[[chimeric larva]])
sort moon desc, level desc
```
soul : -
memory: 
with: 
with2: 

### [[essential periost]] (remains)
workstation :
skill : 
```dataview
table moon, level
from "subjects"
where contains(crafting,[[essential periost]])
sort moon desc, level desc
```
soul : -
memory: 
with: 
with2: 

### [[leathy]] (beverage)

workstation :
skill : 
```dataview
table moon, level
from "subjects"
where contains(crafting,[[leathy]])
sort moon desc, level desc
```
soul : -
memory: 
with: 
with2: 

### [[pyrus auricalcinus]] (sustenance)

workstation :
skill : 
```dataview
table moon, level
from "subjects"
where contains(crafting,[[pyrus auricalcinus]])
sort moon desc, level desc
```
soul : -
memory: 
with: 
with2: 

### [[solomon's preparation]] (beverage)
workstation :
skill : 
```dataview
table moon, level
from "subjects"
where contains(crafting,[[solomon's preparation]])
sort moon desc, level desc
```
soul : -
memory: 
with: 
with2: 

### [[stymphling]] (beast)

workstation :
skill : 
```dataview
table moon, level
from "subjects"
where contains(crafting,[[stymphling]])
sort moon desc, level desc
```
soul : -
memory: 
with: 
with2: 

### [[wormwood dream]] (memory)

workstation :
skill : 

soul : -
memory: 
with: 
with2: 

## level 15

### [[black sapphire wash]] (pigment)

workstation :
skill : 
soul : -
memory: 
with: 
with2: 

### [[didumos]] (memory)

workstation :
skill : 
soul : -
memory: 
with: 
with2: 

### [[forbidden epic]] (memory)

workstation :
skill : 
soul : -
memory: 
with: 
with2: 

### [[perilous imago]] (beast)

workstation :
skill : 
soul : -
memory: 
with: 
with2: 

### [[sacrament ascite]] (beverage)

workstation :
skill : 
soul : -
memory: 
with: 
with2: 

### [[skinshuck mead]] (beverage)

workstation :
skill : 
soul : -
memory: 
with: 
with2: 

### [[wormwood dream]] (memory)

workstation :
skill : 
soul : -
memory: 
with: 
with2: 

# locked rooms

## method

### assistant : [[Mr Kile]] (wood) / [[fisherman]] (winter) 2
### memory 2
```dataview
table moon, level, weather
from "memories"
where moon
sort number(moon) desc
```
### soul 1
```dataview
table moon, level
from "souls"
where moon
sort number(moon)
```
### beverage et sustenance 2 +2 
``` dataview
table moon, location, beverage, sustenance, craftable
from "things"
where moon > 0 and (beverage or sustenance)
sort number(moon) desc
```
### additional
#### wood (mr kile) 1
``` dataview
table moon, location
from "things"
where moon and wood
sort number(moon) desc
```
### tool 1
``` dataview
table moon, location
from "things"
where moon and tool
sort number(moon) desc
```

## rooms to unlock
```dataview
table moon
from "rooms"
where lock and moon > 0
sort number(moon)
```

# unread books

## method

### workstation 

```dataview
table soul_slot,with,with2,with3, location
from "workstation"
where station_type="desk" and contains(soul_slot, "moon")
sort number(moon) desc
```

### soul 1

```dataview
table moon, level
from "souls"
where number(moon)
sort number(moon) desc
```
### memory 2
```dataview
table moon, level, weather
from "memories"
where number(moon)
sort weather, number(moon) desc
```

### skill 4

```dataview
table moon, level
from "subjects" or "language"
where number(moon) >= 2 
sort number(moon) desc
```
### tool/ink 2

```dataview
table moon, tool, ink, location, craftable
from "things"
where moon and (tool or ink) 
sort number(moon) desc
```

## books to read
```dataview
table moon, language, location
from "books"
where moon > 0 and !read
sort language, number(moon)
```
# assistants
```dataview
table moon, fee, season, assistant_type
from "assistants"
where moon > 0
sort moon desc
```
# memories

```dataview
table moon as "value", weather
from "memories"
where moon > 0
sort weather, moon desc
```
# souls

```dataview
table moon
from "souls"
where moon > 0
sort moon
```
# things

## beverage / sustenance

``` dataview
table moon, location
from "things"
where moon > 0 and location and (beverage or sustenance or brewable)
sort number(moon) desc
```

## others

```dataview
table moon as "value", ink, tool, lens, wood, location
from "things"
where moon > 0 and !(beverage or sustenance or brewable)
sort moon desc
```

# skills
```dataview
table moon as "value", level
from "subjects" or "language"
where moon > 0 and number(level) > 0
```

# workstation
```dataview
table moon, soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"moon")
```

# read books

```dataview
table location, memory, subject
from "books"
where moon > 0 and read
sort moon desc
```

# crafting

## level 5

### [[bitterblack salts]] (material)
workstation :
skill : [[Anbary & Lapidary]] / [[Bells & Brazieries]] / [[disciplines of the hammer]] / [[Door & Wall]] / [[Transformations & Liberations]]
soul : -
memory: 
with: 
with2: 

### [[westcott's compounds]] (material)
workstation :
skill : [[Meniscate Reflections]] / [[Pyroglyphics]] / [[Spices & Savours]]
soul : -
memory: 
with: 
with2: 

## level 10

### [[iotic essence]] (liquid)

required : liquid
workstation :
skill : [[Anbary & Lapidary]] / [[Meniscate Reflections]] / [[Pyroglyphics]] / [[Spices & Savours]] / [[Transformations & Liberations]]
soul : -
memory: 
with: 
with2: 

###  [[wire (orichalcum)]] (metal)

workstation : [[workstation/foundry|foundry]]
skill :
```dataview
table forge, level
from "subjects"
where file.name = "Bells & Brazieries" or file.name = "Door & Wall" or file.name = "disciplines of the hammer"
```
soul : 
```dataview
table forge, level
from "souls"
where forge
```

memory: 
```dataview
table forge
from "memories"
where forge
```
with: [[paraffin]]
with2: [[wire (silver)]] 

## level 15

### [[azoth]] (liquid)

### [[iotic essence]] (liquid)

### [[orpiment exultant]] (ink)



# locked rooms

## method
#### assistant

```dataview
table forge, fee, season, additionnal
from "assistants"
where forge > 0
sort forge desc
```
#### memory 2
```dataview
table forge, weather, craftable
from "memories"
where forge > 0
sort weather, forge desc
```
#### soul 2
```dataview
table forge, level
from "souls"
where forge > 0
sort forge desc
```
#### beverage + sustenance 2 + 1
```dataview
table forge, sustenance, beverage, location, craftable
from "things"
where forge > 0 and (sustenance or beverage)
sort weather, forge desc
```
#### additional

##### wood (mr kile)

```dataview
table forge, location, fuel, craftable
from "things"
where forge and wood
sort forge desc
```
#### tool 1

```dataview
table forge, location
from "things"
where forge and tool
sort forge desc
```

## list
```dataview
table forge
from "rooms"
where lock = True and forge > 0
sort number(forge)
```
# unread books

## method
### workstation :
```dataview
table forge, soul_slot, location
from "workstation"
where contains(soul_slot,"forge") and station_type = "desk"
```
### skill 2
```dataview
table forge, level
from "subjects" or "language"
where number(forge) >= 2
sort number(forge) desc
```
### soul 2
```dataview
table forge, level
from "souls"
where forge > 0
sort forge desc
```
### memory 2
```dataview
table forge, weather, craftable
from "memories"
where forge > 0
sort weather, forge desc
```
### tool/ink 1
```dataview
table forge, tool, ink, location
from "things"
where forge and (tool or ink)
sort number(forge) desc
```

## list

```dataview
table forge, language, location
from "books"
where forge > 0 and !read
sort language, number(forge)
```

# memories

```dataview
table forge as "value", weather
from "memories"
where forge > 0
sort weather, forge desc
```
# souls
```dataview
table forge as "value"
from "souls"
where forge > 0
sort forge desc
```

# things

## beverage / sustenance

``` dataview
table forge, location
from "things"
where forge > 0 and location and (beverage or sustenance or brewable)
sort number(forge) desc
```

## for [[workstation/foundry|foundry]]

``` dataview
table forge, glass, metal, stone, liquid, fuel, location
from "things"
where forge > 0 and (glass or metal or stone or liquid or fuel)
sort forge desc, location
```

## others

``` dataview
table forge, tool, ink, location
from "things"
where forge > 0 and !(beverage or sustenance or brewable)
sort forge desc, location
```
# skills
```dataview
table forge, level
from "subjects"  or "language"
where forge > 0 and number(level) > 0
```

# workstations
```dataview
table location, soul_slot, with, with2, with3
from "workstation"
where contains(soul_slot,"forge")
sort forge desc
```
# read books

```dataview
table language, location, memory, subject
from "books"
where forge > 0 and read
sort forge desc
```
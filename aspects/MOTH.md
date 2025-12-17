# crafting

## list

```dataview
table craftable, location, required
from "things" or "memories"
where file.name = "asimel" or file.name = "chimeric larva" or file.name = "nameday riddle" or file.name = "paint-moth-gold" or file.name = "perilous imago" or file.name = "skinshuck mead" or file.name = "tanglebrag" or file.name = "westcott's compounds"
sort file.name
```

## level 5

### [[tanglebrag]] (material)
workstation : [[barber chair]]
skill : 
```dataview
table moth, level
from "subjects"
where file.name = "Edicts Liminal" or file.name = "Resurgences & Emergences" or file.name = "Rites of the Roots" or file.name = "Weaving & Knotworking"
```
soul : [[trist]] 2
memory: / weather: [[Clouds]] 1
with: -
with2: - 

### [[chimeric larva]] (beast)
workstation :
skill : 
```dataview
table moth, level
from "subjects"
where file.name = "Transformations & Liberations"
```
soul : -
memory: / weather: [[Clouds]] 1
with: egg (required)
with2: 
### [[paint-moth-gold]] (pigment)
workstation :
skill : 
```dataview
table moth, level
from "subjects"
where file.name = "Inks of Revelation"
```
soul : 
```dataview
table moth
from "souls"
where moth > 0
sort moth
```
memory: 
with: 
with2: 
### [[westcott's compounds]] (material)
workstation :
skill : 
```dataview
table moth, level
from "subjects"
where file.name = "Sacra Limiae" or file.name = "Solutions & Separations"
```
soul : -
memory: 
with: 
with2: 

## level 10

### [[asimel]] (ink)
#### workstation :
#### skill 1
```dataview
table moth, level
from "subjects"
where file.name = "Inks of Revelation"
```
#### soul 2
```dataview
table moth
from "souls"
where moth > 0
sort number(moth) desc
```
#### memory: 
#### with: 
#### with2: 

### Chimeric Larva (beast)

workstation :
skill : 
```dataview
table moth, level
from "subjects"
where file.name = "Resurgences & Emergences"
```
soul : -
memory: 
with: 
with2: 

### [[nameday riddle]] (memory)

#### workstation
```dataview
table soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"moth")
```


##### barber chair
###### with : soul 1
###### with2 ?

##### dispensary

###### with 1

```dataview
table moth, location, craftable, remains, flower
from "things"
where moth and (remains or flower)
```
###### with2

```dataview
table moth, location, craftable, fuel, liquid, remains
from "things"
where moth and (fuel or liquid or remains)
sort number(moth) desc
```

#### skill 3
```dataview
table moth, level
from "subjects"
where file.name = "Edicts Liminal" or file.name = "Rites of the Roots" or file.name = "Weaving & Knotworking" or file.name = "Sacra Limiae" or file.name = "Solutions & Separations"
```
#### soul 2
```dataview
table moth
from "souls"
where moth > 0
sort moth
```
#### memory 2
```dataview
table moth as "value", weather
from "memories"
where moth > 0
sort weather, moth desc
```


## level 15

### [[perilous imago]] (beast)

### [[skinshuck mead]] (beverage)



# locked rooms

## method
assistant : [[Mr Kile]]
memory : [[inpulse]] 2
soul : [[trist]] 2
beverage : [[rubywise ruin]] 2
tool : [[shears of the sisterhood]] 1
additional (wood) : 

## list
```dataview
table moth
from "rooms"
where lock and moth > 0
sort moth
```

# unread books

## method
workstation : 
skill : [[Edicts Liminal]] 3
soul : 
memory: [[inpulse]] 2
tool:
ink:

## list

```dataview
table moth, language, location
from "books"
where moth > 0
sort moth desc
```
# assistants
```dataview
table moth as "value", fee
from "assistants"
where moth > 0
sort moth desc
```
# memories

```dataview
table moth as "value", weather
from "memories"
where moth > 0
sort weather, moth desc
```

# souls

```dataview
table moth
from "souls"
where moth > 0
sort moth
```
# things

## beverage / sustenance

``` dataview
table moth, location
from "things"
where moth > 0 and location and (beverage or sustenance or brewable)
sort number(moth) desc
```

## others

```dataview
table moth as "value", ink, tool, wood, location
from "things"
where moth > 0 and !(beverage or sustenance or brewable)
sort moth desc
```

# skills
```dataview
table moth, level
from "subjects" or "language"
where moth > 0 and number(level) > 0
```

# workstation
```dataview
table moth, soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"moth")
```

# read books

```dataview
table language, location, memory, subject
from "02-Jeux video/Book of hours/boh-202510/books"
where moth > 0 and read
sort moth desc
```
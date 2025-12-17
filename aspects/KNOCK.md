# crafting

```dataview
table file.folder, location, craftable
from "memories" or "things"
where file.name = "Secret Threshold" or file.name = "amethyst ampoule" or file.name="glassfinger toxin" or file.name = "curious hunch" or file.name = "chimeric larva" or file.name = "gervinite" or file.name = "Orichalcum Wire"
sort  file.folder, craftable desc
```



## level 5

###  [[Secret Threshold]] (memory)
workstation : [[necropsy table]]
skill : [[Door & Wall]] 3
soul : -
memory: [[pattern]] 2
with: 
with2: 

### [[amethyst ampoule]] (liquid, glass)
#### workstation: dispensary + moth orchid
```dataview
table soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"knock") and !contains(station_type,"desk") and !contains(station_type,"bed")
```
#### skill 2

```dataview
table knock, level
from "subjects"
where file.name = "Surgeries & Exsanguinations" or file.name = "Glassblowing & Vesselcrafting" or file.name = "Lockworks & Clockworks" or file.name = "Solutions & Separations" or file.name = "The Great Signs and the Great Scars"
```

#### soul 0

```dataview
table knock
from "souls"
where knock
```
#### memory 2
```dataview
table knock, weather, craftable
from "memories"
where knock
sort weather, knock desc
```
#### with: [[serpentine slab]] 1
#### with2: 

## level 10

### [[glassfinger toxin]] (liquid)

workstation : [[dispensary]]
skill : [[Door & Wall]] 3
soul : -
memory: [[Secret Threshold]] 2 / [[pattern]] 2 - weather: [[Fog]] 3
with: [[dessicated wishworms]] 2
with2: [[mist-kissed water (pitcher)]] 2

### [[curious hunch]] (memory)

workstation : [[necropsy table]]
skill : [[Preliminal Meter]] 2
soul : -
memory: [[Secret Threshold]] 2 / [[pattern]] 2
with: 
with2:

### [[chimeric larva]] (beast)

workstation : [[necropsy table]]
skill : [[Preliminal Meter]]
soul : -
memory: 
with: 
with2:

### [[gervinite]] (metal)

#### required : glass
#### workstation 
```dataview
table soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"knock") and (contains(with,"glass") or contains(with2,"glass") or contains(with3,"glass"))
```

##### slot1 2
```dataview
table knock, location, craftable
from "things"
where knock and glass
sort knock desc
```
##### slot2

```dataview
table knock, location, craftable
from "things"
where knock and (liquid or fuel)
sort knock desc
```
#### skill 2

```dataview
table knock, level
from "subjects"
where file.name = "Lockworks & Clockworks"
```
#### soul 0
```dataview
table knock
from "souls"
where knock
```
#### memory 2
```dataview
table knock, weather, craftable
from "memories"
where knock
sort weather, knock desc
```


### [[Orichalcum Wire]] (metal)

#### required : metal
#### workstation
```dataview
table soul_slot, with, with2, with3, location
from "workstation"
where contains(soul_slot,"knock") and (contains(with,"metal") or contains(with2,"metal") or contains(with3,"metal"))
```

##### solt1 2

```dataview
table knock, location, craftable
from "things"
where knock and metal
sort knock desc
```
##### slot2
```dataview
table knock, location, craftable
from "things"
where knock and (liquid or fuel)
sort knock desc
```

#### skill : 2
```dataview
table knock, level
from "subjects"
where file.name = "Glassblowing & Vesselcrafting"
```

#### soul 0
```dataview
table knock
from "souls"
where knock
```
#### memory 2
```dataview
table knock, weather, craftable
from "memories"
where knock
sort weather, knock desc
```

# locked rooms

## method
### assistant : [[reverend thimothy]] (candle) (1)
### memory 2
```dataview
table knock, weather, craftable
from "memories"
where  knock > 0
sort weather, knock desc
```
### soul 
```dataview
table knock as "value"
from "souls"
where knock > 0
```
### beverage et sustenance 2+1

``` dataview
table knock, location, craftable, beverage, sustenance
from "things"
where knock > 0 and (beverage or sustenance)
sort number(knock) desc, location
```
### additional : [[moth orchid scented candle]] 2
### tool 0

``` dataview
table knock, location, craftable
from "things"
where knock and tool
sort number(knock) desc, location
```

## list
```dataview
table knock
from "rooms"
where lock = True and knock > 0
sort knock desc
```

# unread books

## method
### workstation : [[desk - ambrose]] / [[desk - vagabond]] / [[desk - natan]]
### skill 4


```dataview
table knock, level
from "subjects" or "language"
where knock > 0 and number(level) > 0
sort number(knock) desc
```
### soul 0
```dataview
table knock as "value"
from "souls"
where knock > 0
```
### memory 2
```dataview
table knock, weather, craftable
from "memories"
where  knock > 0
sort weather, knock desc
```
### tool / ink

```dataview
table knock, location, tool, ink, craftable
from "things"
where  knock and (tool or ink)
sort knock desc
```

## list

```dataview
table knock, language, location
from "books"
where knock > 0 and !read
sort language, number(knock)
```
# assistants
```dataview
table knock as "value", fee
from "assistants"
where knock > 0
sort knock desc
```
# memories

```dataview
table knock, weather, craftable
from "memories"
where  knock > 0
sort weather, knock desc
```
# souls
```dataview
table knock as "value"
from "souls"
where knock > 0
```
# things

## beverage / sustenance

``` dataview
table knock, location, craftable
from "things"
where knock > 0 and (beverage or sustenance or brewable)
sort number(knock) desc, location
```

## for [[necropsy table]]


``` dataview
table knock, tool, carcass, material, remains, location, craftable
from "things"
where knock > 0 and (carcass or tool or material or remains)
sort knock desc, location, file.name
```
## for [[dispensary]]

``` dataview
table knock, fuel, flower, remains as "remains x2", liquid, location, craftable
from "things"
where knock > 0 and (flower or fuel or liquid or remains)
sort knock desc, location, file.name
```
## others
``` dataview
table knock, tool, ink, beverage, candle, material, remains, location
from "things"
where knock > 0 and location
sort knock desc, file.name
```
# skills
```dataview
table knock, level
from "subjects" or "language"
where knock > 0 and number(level) > 0
```
# workstation
```dataview
table knock as "value", location
from "workstation"
where contains(soul_slot,"knock")
```

# read books

```dataview
table location, memory, subject
from "books"
where knock > 0 and read
sort knock desc
```
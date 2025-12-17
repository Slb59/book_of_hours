Speak with neighbors or visitors up to 5 times.
Cannot use same action twice.
- Drink and gossip.
- Share some food.
- Talk about weather or memories.
- Help with Soul.
- Lend a Tool.

Some visitors have an additional talking point. 
Using Edge (no money) in The Sweet Bones will get you a memory.
Can put fatigued Soul in Sweet Bones with money for rest and relaxation.

# neighbors
```dataview
table additionnal,edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "assistants"
where assistant_type = "Neighbors"
```
# visitors
Poet is good for unlocking Sky rooms because it seems easier to get flowers with Sky than food and drink. 

```dataview
table season, additionnal, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "assistants"
where assistant_type = "visitor"
```
# seasonnal worker

For the seasonal workers, only use shilling and no elements of the soul!
```dataview
table season, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "assistants"
where assistant_type = "worker"
```

# others

```dataview
table location, season, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, scale, sky, winter
from "assistants"
where assistant_type != "Neighbors" and assistant_type != "visitor" and assistant_type != "worker" and file.name != "0 - all assistants"
```

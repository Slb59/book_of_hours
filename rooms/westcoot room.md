---
lock: false
forge: "5"
lantern: "5"
locked_name: smoking room
period: "[[curia]]"
---
# things
```dataview
table 
from "02-Jeux video/Book of hours/boh-202510/things"
where location = [[westcoot room]]
```

# workstations

```dataview
table challenge, soul, number
from "02-Jeux video/Book of hours/boh-202510/workstation"
where location = [[westcoot room]]
```
# books


```dataview
table memory
from "02-Jeux video/Book of hours/boh-202510/books"
where location = [[westcoot room]]
```
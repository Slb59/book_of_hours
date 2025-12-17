---
forge: "2"
heart: "1"
knock: "1"
lock: false
period: "[[baronial]]"
locked_name: Lodge at the Gate
---
# books

```dataview
table read
from "books"
where location = [[keeper's lodge]]
```


# things
```dataview
table number, beverage, tool
from "things"
where location = [[keeper's lodge]]
```
# workstation

```dataview
table 
from "workstation"
where location = [[keeper's lodge]]
```
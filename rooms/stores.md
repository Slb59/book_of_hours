---
lock: false
grail: "8"
heart: "8"
moon: "8"
locked_name: heart haunted room
period: "[[baronial]]"
---
# things
```dataview
table number
from "things"
where location = [[stores]]
```

# workstations

```dataview
table challenge, soul_solt, with, with2
from "workstation"
where location = [[stores]]
```

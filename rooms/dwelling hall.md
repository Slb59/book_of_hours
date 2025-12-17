---
lock: false
edge: "8"
grail: "8"
locked_name: dim hall
period: "[[curia]]"
---
# things
```dataview
table 
from "things"
where location = [[dwelling hall]]
```

# workstations

```dataview
table challenge, soul, number
from "workstation"
where location = [[dwelling hall]]
```

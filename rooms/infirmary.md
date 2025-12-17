---
lock: false
heart: "4"
rose: "4"
period: "[[baronial]]"
locked_name: infirmary
---
# things

```dataview
table 
from "things"
where location = [[infirmary]]
```

# workstations

```dataview
table challenge, soul, number
from "workstation"
where location = [[infirmary]]
```

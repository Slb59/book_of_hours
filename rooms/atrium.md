---
lock: false
knock: "5"
lantern: "5"
locked_name: shadowed atrium
period: "[[solar]]"
---
# things
```dataview
table 
from "things"
where location = [[atrium]]
```

# workstations

```dataview
table challenge, soul, number
from "workstation"
where location = [[atrium]]
```

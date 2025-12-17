---
lock: false
locked_name: infested wine cellar
grail: "10"
moth: "10"
---
# things
```dataview
table number
from "things"
where location = [[wine cellar]]
```

# workstations

```dataview
table challenge, soul_solt, with, with2
from "workstation"
where location = [[wine cellar]]
```

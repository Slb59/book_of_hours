---
lock: false
forge: "3"
heart: "3"
lantern: "3"
scale: "3"
locked_name: abandonned librarian's quarters
period: "[[curia]]"
---
# things
```dataview
table number
from "things"
where location = [[librarian's quarters]]
```

# workstations

```dataview
table challenge, soul_slot, with, with2, number
from "workstation"
where location = [[librarian's quarters]]
```

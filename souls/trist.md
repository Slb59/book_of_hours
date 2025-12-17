---
moon: "1"
moth: "2"
number: "2"
level: 1
---

```dataview
table level, soul, wisdom, lantern, winter
from "subjects" or "language" 
where soul  and contains(soul,[[trist]])
```


```dataview
table location, soul_slot, with, with2, with3_
from "workstation"
where contains(challenge,[[Hushery]]) 
```
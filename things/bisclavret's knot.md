---
location: "[[radiant stairs]]"
craftable:
  - "[[SCALE#level 5]]"
moth: "1"
scale: "2"
mark: true
number: "2"
---
```dataview
table location, soul_slot, with, with2, with3
from "workstation"
where contains(with, "mark") or contains(with2, "mark") or contains(with3, "mark")
```

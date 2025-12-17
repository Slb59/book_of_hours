# desks
```dataview
table challenge, soul_slot, location
from "workstation"
where station_type = "desk"
```
# bed
```dataview
table occupant, soul_slot, location
from "workstation"
where station_type = "bed"
```
# fireplace

```dataview
table location
from "workstation"
where station_type = "fireplace"
```
# others


```dataview
table challenge, soul_slot, with, with2, with3, location
from "workstation"
where station_type != "desk" and station_type != "fireplace" and station_type != "bed"
```

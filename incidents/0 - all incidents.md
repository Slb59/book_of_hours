
# unsolved
```dataview
table 
from "incidents"
where solve = False
sort file.name
```
# solved
```dataview
table 
from "incidents"
where solve = True
```
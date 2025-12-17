---
lock: false
period: "[[baronial]]"
grail: "2"
sky: "2"
locked_name: "Watchman's Tower: Top Floor"
---
# books
```dataview
table 
from "02-Jeux video/Book of hours/boh-202510/books"
where location = [[watchman's tower - observatory]]
```

# things
```dataview
table 
from "02-Jeux video/Book of hours/boh-202510/things"
where location = [[watchman's tower - observatory]]
```

# workstations
```dataview
table challenge, soul
from "02-Jeux video/Book of hours/boh-202510/workstation"
where location = [[watchman's tower - observatory]]
```
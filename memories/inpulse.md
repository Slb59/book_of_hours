---
moth: "2"
nectar: "1"
---

# books

```dataview
table location, read
from "books"
where contains(memory, [[inpulse]])
sort file.name
```

---
nectar: "2"
scale: "2"
---
# books

```dataview
table location, read
from "books"
where contains(memory, [[Earth Sign]])
sort file.name
```
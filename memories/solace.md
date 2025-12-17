---
heart: "2"
sky: "1"
---
# books

```dataview
table location, read
from "books"
where contains(memory, [[solace]])
sort file.name
```

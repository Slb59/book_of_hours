---
forge: "1"
winter: "2"
---
# books

```dataview
table location, read
from "books"
where contains(memory, [[regret]])
sort file.name
```

---
forge: "1"
knock: "2"
---
# books

```dataview
table location, read
from "books"
where contains(memory, [[pattern]])
sort file.name
```

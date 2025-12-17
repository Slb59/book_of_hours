## pigment
```dataview
table location, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "things"
where liquid and pigment
```

# glass


```dataview
table location, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "things"
where liquid and glass
```

# fuel


```dataview
table location, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "things"
where liquid and fuel
```

# ink


```dataview
table location, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "things"
where liquid and ink
```

# others


```dataview
table location, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "things"
where liquid and !pigment and !glass and !fuel and !ink
```
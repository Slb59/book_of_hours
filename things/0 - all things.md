

# beverages
```dataview
table location, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "things"
where beverage = True or brewable = True
```

# ink

```dataview
table location, scale, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "things"
where !tool and !beverage and !brewable and location and ink
```

# caches

```dataview
table cache, location
from "things"
where location and cache
```

# metal

```dataview
table location, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "things"
where location and metal
```



# others

```dataview
table location, gem, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "things"
where !tool and !beverage and !brewable and location and !ink and !cache and !metal
```
# discards
```dataview
table location, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "things"
where !location
```

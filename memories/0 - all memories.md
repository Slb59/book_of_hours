# weather

``` dataview
table season
from "memories"
where weather
```

# memories

and (number(edge) > 2 or number(forge) > 3) or number(grail) > 2 or number(heart) > 2 or number(knock) > 2 or number(lantern) > 2 or number(moon) > 2 or number(moth) > 2 or number(nectar) > 2 or number(rose) > 2 or number(sky) > 2 or number(winter) > 2  

``` dataview
table edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter
from "memories"
where !weather and !contains(file.name, "0 - all memories")

```
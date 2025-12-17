# search by level

## level 4
```dataview
table language, location, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter, scale
from "books"
where !read and !contains(file.name, "uncatalogued")
and ((edge and number(edge)<=4) or (forge and number(forge)<=4) or (grail and number(grail)<=4) or (heart and number(heart)<=4) or (knock and number(knock)<=4) or (lantern and number(lantern)<=4) or (moon and number(moon)<=4) or (moth and number(moth)<=4) or (neactar and number(nectar)<=4) or (rose and number(rose)<=4) or (sky and number(sky)<=4) or (winter and number(winter)<=4) or (scale and number(scale)<=4))
sort language, file.name
```

## level 6

```dataview
table language, location, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter, scale
from "books"
where !read and !contains(file.name, "uncatalogued")
and (number(edge)=6 or number(forge)=6 or number(grail)=6 or number(heart)=6 or number(knock)=6 or number(lantern)=6 or number(moon)=6 or number(moth)=6 or number(nectar)=6 or number(rose)=6 or number(sky)=6 or number(winter)=6 or number(scale)=6)
sort language, file.name
```


## level 8

```dataview
table language, location, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter, scale
from "books"
where !read and !contains(file.name, "uncatalogued")
and (number(edge)=8 or number(forge)=8 or number(grail)=8 or number(heart)=8 or number(knock)=8 or number(lantern)=8 or number(moon)=8 or number(moth)=8 or number(nectar)=8 or number(rose)=8 or number(sky)=8 or number(winter)=8 or number(scale)=8)
sort language, file.name
```

## level 10

```dataview
table language, location, edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter, scale
from "books"
where !read and !contains(file.name, "uncatalogued")
and (number(edge)=10 or number(forge)=10 or number(grail)=10 or number(heart)=10 or number(knock)=10 or number(lantern)=10 or number(moon)=10 or number(moth)=10 or number(nectar)=10 or number(rose)=10 or number(sky)=10 or number(winter)=10 or number(scale)=10)
sort language, file.name
```
# uncatalogued
```dataview
table period
from "books"
where read = False
and contains(file.name, "uncatalogued") 
sort period, file.name
```

# unreads 
## [[EDGE]]

```dataview
table edge, language, location
from "books"
where read = False
and !contains(file.name, "uncatalogued")
and edge > 0
sort number(edge), language, file.name
```

## [[FORGE]]


```dataview
table forge, language, location
from "books"
where read = False
and !contains(file.name, "uncatalogued")
and forge > 0
sort number(forge), language, file.name
```
## [[GRAIL]]


```dataview
table grail, language, location
from "books"
where read = False
and !contains(file.name, "uncatalogued")
and grail > 0
sort number(grail), language, file.name
```
## [[HEART]]


```dataview
table heart, language, location
from "books"
where read = False
and !contains(file.name, "uncatalogued")
and heart > 0
sort number(heart), language, file.name
```
## [[KNOCK]]

```dataview
table knock, language, location
from "books"
where read = False
and !contains(file.name, "uncatalogued")
and knock > 0
sort number(knock), language, file.name
```
## [[LANTERN]]

```dataview
table lantern, language, location
from "books"
where read = False
and !contains(file.name, "uncatalogued")
and lantern > 0
sort language, number(lantern), file.name
```
## [[MOON]]

```dataview
table moon, language, location
from "books"
where read = False
and !contains(file.name, "uncatalogued")
and moon > 0
sort language, number(moon), file.name
```
## moth

```dataview
table moth, language, location
from "02-Jeux video/Book of hours/boh-202510/books"
where read = False
and !contains(file.name, "uncatalogued")
and moth > 0
sort number(moth), language, file.name
```
## [[nectar]]


```dataview
table nectar, language, location
from "02-Jeux video/Book of hours/boh-202510/books"
where read = False
and !contains(file.name, "uncatalogued")
and nectar > 0
sort number(nectar), language, file.name
```
## rose

```dataview
table rose, language, location
from "02-Jeux video/Book of hours/boh-202510/books"
where read = False
and !contains(file.name, "uncatalogued")
and rose > 0
sort number(rose), language, file.name
```
## [[SKY]]


```dataview
table sky, language, location, read, subject
from "books"
where !contains(file.name, "uncatalogued")
and sky > 0
sort read, number(sky), language, file.name
```
## winter
```dataview
table winter, language, location
from "02-Jeux video/Book of hours/boh-202510/books"
where read = False
and !contains(file.name, "uncatalogued")
and winter > 0
sort number(winter), language, file.name
```


# reads

```dataviewjs
// Dossier de base
const books = dv.pages('"02-Jeux video/Book of hours/boh-202510/books"')
  .where(p => p.read === true).array();

const aspects = [
  "edge", "forge", "grail", "heart", "knock", "lantern",
  "moon", "moth", "nectar", "rose", "sky", "winter"
];

books.sort((a, b) => {
  const aspectsA = aspects.filter(x => a[x] && a[x] > 0).join(", ");
  const aspectsB = aspects.filter(x => b[x] && b[x] > 0).join(", ");
  return aspectsA.localeCompare(aspectsB);
});

dv.table(
  ["Book", "Language", "Aspect", "Location"],
  books.map(book => {
    // nom du fichier (titre ou basename)
    const bookName = book.file.name;

    const positiveAspects = aspects
      .filter(a => book[a] && book[a] > 0)
      .map(a => a.charAt(0).toUpperCase() + a.slice(1)); 
    

    return [
      dv.fileLink(book.file.path),
      book.language,
      positiveAspects.join(", "),
      book.location
    ];
  })
);
```
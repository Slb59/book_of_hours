# locks

```dataview
table edge, forge, grail, heart, knock, lantern, moon, moth, nectar, rose, sky, winter, scale
from "rooms"
where lock = True
```

# unlocks

```dataviewjs
// Dossier de base
const rooms = dv.pages('"rooms"')
  .where(p => p.lock === false)
  .array();

const order = ["dawn", "solar", "baronial", "curia", "nocturnal"];

// extrait le nom du fichier du lien period
function periodName(room) {
  if (!room.period) return "";
  const path = room.period.path ?? "";
  const name = path.split("/").pop().replace(".md", "").toLowerCase();
  console.log(`Periodname(${room.file.name}) = ${name}`);
  return name;
}

rooms.sort((a, b) => {
  const pa = periodName(a);
  const pb = periodName(b);
  
  console.log(`Comparing: ${a.file.name} [${pa}] vs ${b.file.name} [${pb}]`);

  // Si l'un des deux n'a pas de période, il passe avant
  if (!pa && pb) return -1;
  if (pa && !pb) return 1;

  // Sinon, tri selon l’ordre
  const ia = order.indexOf(pa);
  const ib = order.indexOf(pb);

  if (ia === -1 && ib === -1) return pa.localeCompare(pb);
  if (ia === -1) return 1;
  if (ib === -1) return -1;
  return ia - ib;
});


dv.table(
  ["Room", "Period", "Books", "Things", "Workstations"],
  rooms.map(room => {
    // nom du fichier (titre ou basename)
    const roomName = room.file.name;
    const period = room.period;

    // pour chaque type (books, things, workstations)
    const books = dv.pages(`"books"`).where(b => b.location && b.location.path === room.file.path);
    const things = dv.pages(`"things"`).where(b => b.location && b.location.path === room.file.path);
    const workstations = dv.pages(`"workstation"`).where(b => b.location && b.location.path === room.file.path);

    return [
      dv.fileLink(room.file.path),  // lien vers la room
      room.period ?? "",
      books.length,
      things.length,
      workstations.length
    ];
  })
);
```

# skills

```dataviewjs
// Dossier de base
const skills = dv.pages('"02-Jeux video/Book of hours/boh-202510/subjects"')
  .where(p => 
		p.tree && 
		p.tree.some(t => t.path && t.path.endsWith("Birdsong.md"))
	)
	.array();

const aspects = [
  "edge", "forge", "grail", "heart", "knock", "lantern",
  "moon", "moth", "nectar", "rose", "sky", "winter", "scale"
];

skills.sort((a, b) => {
  const aspectsA = aspects.filter(x => a[x] && a[x] > 0).join(", ");
  const aspectsB = aspects.filter(x => b[x] && b[x] > 0).join(", ");
  return aspectsA.localeCompare(aspectsB);
});

dv.table(
  ["Skill", "Level", "Aspects"],
  skills.map(skill => {
    // nom du fichier (titre ou basename)
    const sillName = skill.file.name;

    const positiveAspects = aspects
      .filter(a => skill[a] && skill[a] > 0)
      .map(a => a.charAt(0).toUpperCase() + a.slice(1)); 
    

    return [
      dv.fileLink(skill.file.path),
      skill.level,
      positiveAspects.join(", ")
    ];
  })
);
```

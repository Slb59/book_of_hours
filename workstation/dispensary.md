---
location: "[[motley tower - dispensary]]"
soul_slot:
  - heart
  - knock
  - moth
  - nectar
skill_slot:
  - heart
  - knock
  - moth
  - nectar
memory_slot:
  - heart
  - knock
  - moth
  - nectar
challenge: 5-10-15
station_type:
with:
  - flower
  - remains
with2:
  - fuel
  - liquid
  - remains
---
# slot1

```dataview
table knock, heart, moth, nectar, location, craftable, gathered
from "things"
where (knock or heart or moth or nectar) and (flower or remains)
sort knock desc
```



# Te vergelijken architectuurvarianten (11 december 2026)

| Variant | Hoe het werkt | Wat een nieuw model vraagt | Status |
| --- | --- | --- | --- |
| A. Baseline (if/switch) | Eén veilingklasse met op elk variatiepunt `if (model == ...)` | Overal een extra `else if` | Kern |
| B. Strategy | Elk model is één klasse met dezelfde vaste methodes (bod valideren, winnaar bepalen, afrekenen, ...) | Eén nieuwe klasse | Kern |
| D. Plugin-bibliotheek met schema | Elk model registreert zich in een bibliotheek en beschrijft zijn eigen properties en instellingen in een schema; de frontend bouwt het formulier dynamisch op basis van dat schema | Eén plugin met schema | Kern (eigen hypothese, zie logboek 10/12) |
| C. Policy-compositie | Een model is een combinatie van losse regels (bodregel, eindregel, prijsregel, afrekenregel) | Bestaande regels combineren, soms één nieuwe regel | Optioneel, als er tijd is |

## Waarom deze keuze

- **A** is het vergelijkingspunt: de manier waarop het zonder bewust ontwerp gebouwd wordt.
  Zonder A kan niet aangetoond worden dat B of D iets oplost.
- **B** is het klassieke ontwerppatroon uit de literatuur.
- **D** is mijn eigen idee; door het naast A en B te testen wordt de hypothese getoetst,
  niet verdedigd.
- **C** valt af als kern om de hoeveelheid werk haalbaar te houden (4 varianten × 3 modellen).

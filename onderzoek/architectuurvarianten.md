# Te vergelijken architectuurvarianten

Gekozen op 11 december 2026, opzet in twee fasen vastgelegd op 17 december 2026.

| Variant | Hoe het werkt | Wat een nieuw model vraagt | Fase |
| --- | --- | --- | --- |
| A. Baseline (if/switch) | Eén veilingklasse met op elk variatiepunt `if (model == ...)` | Overal een extra `else if` | 1 |
| B. Strategy | Eén interface voor alle modellen, elk model is één klasse die die interface volgt | Eén nieuwe klasse | 1 |
| C. Policy-compositie | Een model is een combinatie van losse regels (bodregel, eindregel, prijsregel, afrekenregel) | Bestaande regels combineren, soms één nieuwe regel | 1 |
| D. Plugin-bibliotheek met schema | De beste variant uit fase 1, uitgebreid met een bibliotheek waarin elk model zich registreert en zijn eigen properties en instellingen in een schema beschrijft. De frontend bouwt het formulier dynamisch op basis van dat schema | Eén plugin met schema | 2 |

## Opzet in twee fasen

Het onderzoek gaat over twee dingen:

1. **Gedrag:** hoe de regels van een veilingmodel georganiseerd zijn (A, B, C).
2. **Instellingen en registratie:** hoe elk model zijn eigen properties en instellingen
   beschrijft en hoe een tenant zijn modellen kiest (D).

| Fase | Wat | Wat het bewijst |
| --- | --- | --- |
| 1 | A, B en C bouwen. Elk regelt instellingen op de gewone manier: vaste velden en een vaste validatie per model in de code | Welke manier van gedrag organiseren het minst aanpassingen vraagt |
| 2 | D bouwen op de winnaar van fase 1 | Wat de plugin- en schemalaag daar nog aan toevoegt |

Omdat D alleen verschilt van zijn basis door de plugin- en schemalaag, is elk gemeten
verschil aan die laag toe te schrijven.

**Meting bij het toevoegen van All-pay:** gewijzigde code apart tellen in twee groepen.

- **Gedragscode:** bod, winnaar, prijs, afrekening
- **Instellingscode:** velden, validatie, formulier

## Waarom deze keuze

- **A** is het vergelijkingspunt: de manier waarop het zonder bewust ontwerp gebouwd wordt.
  Zonder A kan niet aangetoond worden dat de andere varianten iets oplossen.
- **B** is het klassieke ontwerppatroon uit de literatuur.
- **C** is een tweede bekend patroon: het splitst een model op in losse regels in plaats van
  één klasse per model. Eerst als optie gezien vanwege de hoeveelheid werk,
  daarna toch als kern gekozen (11/12).
- **D** is mijn eigen idee. Door het naast de standaardoplossingen te testen wordt de
  hypothese getoetst, niet verdedigd.
- **Twee fasen** omdat D vooral over instellingen en registratie gaat en het gedrag binnen
  een plugin niet vastlegt. D zomaar naast B en C zetten zou appels met peren vergelijken.

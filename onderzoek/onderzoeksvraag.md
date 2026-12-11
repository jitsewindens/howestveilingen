# Onderzoeksvraag

## Huidige versie (v3, 11 december 2026)

> Hoe kunnen meerdere veilingmodellen, elk met hun eigen eigenschappen, instellingen en
> regels, naast elkaar werken binnen een tenant, zonder dat per veilingmodel veel
> bestaande code moet worden aangepast of toegevoegd, en wat kost die flexibiliteit aan
> complexiteit?

**Meetmethode:** na het ontwerp wordt een extra, vooraf niet gekend veilingmodel
toegevoegd. Hoeveel bestaande code daarvoor moet veranderen, maakt de vraag meetbaar.

## Eerdere versies

| Versie | Formulering (kort) | Waarom aangepast |
| --- | --- | --- |
| v1 | Welke architecturale aanpak laat toe een nieuw veilingmodel toe te voegen met zo weinig mogelijk wijzigingen aan bestaande code, en wat kost die flexibiliteit? | Te algemeen: de eis dat een tenant zelf kiest welke modellen beschikbaar zijn, ontbrak |
| v2 | Hoe ontwerp je een bibliotheek van veilingmodellen waaruit elke tenant kiest, zodat een nieuw model kan worden toegevoegd zonder bestaande code aan te passen? | Bevatte al de oplossing (bibliotheek); daarna nog onduidelijk *waaraan* een model wordt toegevoegd |
| v3 | Zie hierboven | Het probleem is dat modellen met eigen eigenschappen, instellingen en regels naast elkaar werken; "een model toevoegen" is de meetmethode, niet de vraag |

## Open punten

- Kiest de verkoper per veiling welk model die veiling gebruikt, als een tenant meerdere modellen activeert?

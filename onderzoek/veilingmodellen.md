# Gekozen veilingmodellen (11 december 2026)

| Model | Rol | Waarin het anders is |
| --- | --- | --- |
| Engels (eBay-stijl) | Ontwerp | Basis uit de opdracht: stijgende biedingen, anti-sniping |
| Nederlands | Ontwerp | Prijs daalt; het eerste bod wint meteen |
| Vickrey | Ontwerp | Biedingen verborgen; winnaar betaalt het tweede hoogste bod |
| All-pay | Test (pas na het ontwerp) | Iedere bieder betaalt zijn bod |
| Kaarsveiling | Optioneel tweede test | Eindigt op een willekeurig moment |

## Dekking van de variatiepunten (uit de Event Storming)

| Variatiepunt | Gedekt door |
| --- | --- |
| Instellingen die de verkoper invult | Nederlands (prijsdaling per tijdseenheid) |
| Wat de bieder ziet | Vickrey (biedingen verborgen) |
| Wanneer een bod geldig is | Engels vs. Nederlands |
| Wanneer de veiling eindigt | Engels (anti-sniping) vs. Nederlands (eerste bod) |
| Wie wint en welke prijs | Vickrey (tweede hoogste bod) |
| Wie betaalt | All-pay (iedereen) |

## Waarom deze keuze

- Elk variatiepunt wordt door minstens één model geraakt; meer modellen zonder nieuw
  variatiepunt geven meer werk maar geen sterker bewijs.
- Het testmodel telt niet mee tijdens het ontwerp, zodat de meting eerlijk is.
- Eén testmodel is één meting; de kaarsveiling herhaalt de meting als er tijd is,
  anders wordt dit als beperking vermeld.

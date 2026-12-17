# Uitleg van de architectuurvarianten

Werknotities om te begrijpen wat elke variant is, waarom ze in het onderzoek zit en hoe ze
er in code uitziet. De codevoorbeelden zijn vereenvoudigd (TypeScript-achtig) en dienen
alleen ter illustratie. De genoemde bronnen worden nog opgezocht en samengevat in de
literatuurstudie.

Besproken op 17 december 2026.

---

## Hoe alles samenhangt

1. **Het probleem:** veilingmodellen verschillen op veel plaatsen. Wie dat naïef bouwt, moet
   bij elk nieuw model overal code aanpassen (**shotgun surgery**).
2. **Het doel:** code die uitbreidbaar is zonder ze aan te passen (**Open/Closed-principe**).
3. **De mogelijke oplossingen:** de architectuurvarianten A, B, C en D.
4. **Het kader:** de domeinlaag van een **hexagonale architectuur**, verplicht in de opdracht.

---

## Open/Closed-principe

**Wat:** code moet open zijn voor uitbreiding, maar gesloten voor aanpassing. Nieuw gedrag
voeg je toe met nieuwe code, zonder bestaande, werkende code te wijzigen.

**Waarom belangrijk:** elke aanpassing aan bestaande code kan iets breken dat al werkte. Wie
Vickrey toevoegt en daarvoor `bepaalWinnaar()` moet wijzigen, riskeert fouten in de Engelse
veiling.

**In dit onderzoek:**
- Gesloten: de code van Engels, Nederlands en Vickrey, die werkt en getest is.
- Open: All-pay toevoegen zonder die drie aan te raken.

**Op te zoeken bronnen:** Bertrand Meyer, Robert C. Martin.

---

## Shotgun surgery en variant A (baseline)

**Wat:** een "code smell" waarbij één wijziging aanpassingen op veel plaatsen tegelijk vraagt.

**Variant A** bouwt alles in één veilingklasse met een `if` per model op elk variatiepunt:

```ts
class Veiling {
  model: "engels" | "nederlands";

  plaatsBod(bod) {
    if (this.model === "engels") { /* hoger dan huidig bod */ }
    else if (this.model === "nederlands") { /* eerste bod wint */ }
  }

  bepaalWinnaar() {
    if (this.model === "engels") { /* hoogste bod */ }
    else if (this.model === "nederlands") { /* eerste bieder */ }
  }

  rekenAf() {
    if (this.model === "engels") { /* winnaar betaalt eigen bod */ }
    else if (this.model === "nederlands") { /* winnaar betaalt klokprijs */ }
  }
}
```

**Gevolg:** de regels van één model staan verspreid over de hele klasse. Een nieuw model
betekent in elke methode een extra `else if`.

**Waarom in het onderzoek:** vergelijkingspunt. Zonder A kan niet aangetoond worden dat de
andere varianten iets oplossen.

**Op te zoeken bron:** Martin Fowler, *Refactoring* (shotgun surgery, "Replace Conditional
with Polymorphism").

---

## Variant B: Strategy pattern

**Wat:** een taak die op verschillende manieren kan gebeuren, waarbij elke manier een eigen
uitwisselbare klasse ("strategie") is.

| Onderdeel | Betekenis | In dit onderzoek |
| --- | --- | --- |
| Interface | De afspraak: welke methodes elke strategie heeft | `VeilingModel` |
| Concrete strategieën | Eén klasse per manier | `Engels`, `Nederlands`, `Vickrey` |
| Context | Gebruikt een strategie zonder te weten welke | `Veiling` |

```ts
interface VeilingModel {
  plaatsBod(bod: Bod): void;
  bepaalWinnaar(): Bod;
  rekenAf(): Betaling[];
}

class Engels     implements VeilingModel { /* alle regels van Engels */ }
class Nederlands implements VeilingModel { /* alle regels van Nederlands */ }
class Vickrey    implements VeilingModel { /* alle regels van Vickrey */ }

class Veiling {
  constructor(private model: VeilingModel) {}   // de veiling HEEFT een model
}
```

**Eén interface voor alle modellen.** Elke klasse vult alle methodes in, ook als een methode
voor dat model weinig betekent.

**Zwak punt:** heeft een nieuw model iets nodig wat de interface niet kent (bv. "alle bieders
betalen"), dan verandert de interface en moeten alle bestaande klassen mee veranderen.
Daarnaast wordt gelijke logica vaak gekopieerd tussen modellen (bv. "één geheim bod" bij
Vickrey en All-pay).

**Op te zoeken bron:** Gamma, Helm, Johnson & Vlissides, *Design Patterns* (1994).

---

## Variant C: policy-compositie

**Wat:** het gedrag wordt opgeknipt in kleine regels, één per variatiepunt. Een model is een
combinatie van zulke regels.

| Regel | Varianten |
| --- | --- |
| Bodregel | hoger dan vorig bod · eerste bod wint · één geheim bod |
| Zichtbaarheid | open · verborgen |
| Eindregel | vaste tijd + anti-sniping · bij eerste bod · willekeurig moment |
| Prijsregel | eigen bod · tweede hoogste bod · huidige klokprijs |
| Afrekenregel | enkel winnaar betaalt · iedereen betaalt |

```ts
// kleine interfaces, één per regel
interface BodRegel     { isGeldig(bod: Bod, veiling: Veiling): boolean; }
interface PrijsRegel   { bepaalPrijs(biedingen: Bod[]): number; }
interface AfrekenRegel { rekenAf(biedingen: Bod[], winnaar: Bod, prijs: number): Betaling[]; }

// varianten van regels
class HogerDanVorigBod      implements BodRegel     { /* ... */ }
class EenGeheimBodPerBieder implements BodRegel     { /* ... */ }
class EigenBod              implements PrijsRegel   { /* ... */ }
class TweedeHoogsteBod      implements PrijsRegel   { /* ... */ }
class EnkelWinnaarBetaalt   implements AfrekenRegel { /* ... */ }

// een model is een combinatie
class VeilingModel {
  constructor(public bodRegel: BodRegel, public prijsRegel: PrijsRegel,
              public afrekenRegel: AfrekenRegel) {}
}

const engels  = new VeilingModel(new HogerDanVorigBod(),      new EigenBod(),         new EnkelWinnaarBetaalt());
const vickrey = new VeilingModel(new EenGeheimBodPerBieder(), new TweedeHoogsteBod(), new EnkelWinnaarBetaalt());

// de veiling vraagt het aan de juiste regel, zonder if per model
class Veiling {
  constructor(private model: VeilingModel) {}
  plaatsBod(bod: Bod) {
    if (!this.model.bodRegel.isGeldig(bod, this)) throw new Error("Bod geweigerd");
  }
}
```

**All-pay toevoegen:**

```ts
class IedereenBetaalt implements AfrekenRegel { /* elke bieder betaalt zijn bod */ }

const allPay = new VeilingModel(new EenGeheimBodPerBieder(), new EigenBod(), new IedereenBetaalt());
```

**Verschil met B:**

| | Variant B | Variant C |
| --- | --- | --- |
| Wat je schrijft voor All-pay | Een volledige nieuwe klasse met alle methodes | Alleen de nieuwe afrekenregel + een combinatie |
| Gedeelde logica (bv. "één geheim bod") | Opnieuw geschreven of gekopieerd | Hergebruikt |
| Als iets niet in de interface past | De ene grote interface verandert, alle modellen moeten mee | Alleen de kleine interface van die regel verandert |

**Nadelen:** meer kleine klassen (moeilijker om één model in één oogopslag te zien) en niet
elke combinatie is zinvol, wat extra bewaking vraagt.

**Mogelijk probleem al zichtbaar:** de veiling gaat ervan uit dat het hoogste bod wint. Bij
de Nederlandse veiling wint het eerste bod, dus daar is ook een "winnaarregel" nodig.

**Op te zoeken bronnen:** Eric Evans, *Domain-Driven Design* (policy, specification pattern),
Robert C. Martin (Interface Segregation Principle).

---

## Variant D: plugin-bibliotheek met schema

**Drie delen:**

1. **Plugin:** een veilingmodel als zelfstandig pakketje dat zichzelf beschrijft.

```ts
interface VeilingPlugin {
  id: string;                  // "vickrey"
  naam: string;                // "Vickrey-veiling"
  instellingenSchema: Schema;  // welke instellingen de verkoper invult
  maakVeiling(instellingen): Veiling;
}
```

2. **Schema:** de instellingen van een model als beschrijving in plaats van code, bv. in
   JSON Schema. De frontend bouwt er automatisch een formulier mee, de backend controleert
   er de ingevulde waarden mee.

```json
{
  "startprijs":     { "type": "number", "minimum": 0 },
  "prijsdaling":    { "type": "number", "minimum": 1 },
  "stapInSeconden": { "type": "integer" }
}
```

3. **Bibliotheek:** een register van alle plugins, waaruit elke tenant kiest.

```ts
bibliotheek.registreer(engelsPlugin);
bibliotheek.registreer(vickreyPlugin);

tenant.actieveModellen = ["engels", "vickrey"];
```

**Belangrijk inzicht:** hoe het gedrag binnen een plugin werkt (`maakVeiling()`), legt D niet
vast. Daarbinnen kan B of C zitten. D gaat vooral over registratie, keuze per tenant en
instellingen. Daarom wordt D in fase 2 gebouwd op de beste variant uit fase 1
(zie `architectuurvarianten.md`).

**Op te zoeken bronnen:** Martin Fowler, *Patterns of Enterprise Application Architecture*
(Plugin), Mark Richards (microkernel-architectuur), de JSON Schema-specificatie.

---

## Hexagonale architectuur

Nog te bespreken.

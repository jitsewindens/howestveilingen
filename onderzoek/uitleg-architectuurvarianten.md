# Architectuurvarianten voor variabel gedrag

Gecontroleerd tegen de bronnen in `bronnen/architectuurvarianten.md` (17 december 2026).
De codevoorbeelden zijn vereenvoudigd en in TypeScript-achtige syntax geschreven.

---

## Open/Closed-principe

Het Open/Closed-principe stelt dat softwarecomponenten open moeten zijn voor uitbreiding,
maar gesloten voor aanpassing. Nieuw gedrag wordt toegevoegd door nieuwe code te schrijven,
zonder bestaande, werkende code te wijzigen.

Het principe vertrekt van het risico dat elke aanpassing aan bestaande code met zich
meebrengt. Code die al getest is en werkt, kan bij een wijziging opnieuw fouten bevatten.
Een systeem dat uitgebreid kan worden zonder bestaande onderdelen te raken, beperkt dat
risico en de hoeveelheid hertesten.

Het principe werd geformuleerd door Bertrand Meyer en later populair gemaakt door
Robert C. Martin als onderdeel van de SOLID-principes.

---

## Shotgun surgery en conditionele logica

Shotgun surgery is een "code smell": een kenmerk van code dat wijst op een ontwerpprobleem.
Er is sprake van shotgun surgery wanneer één wijziging aanpassingen op veel verschillende
plaatsen tegelijk vereist.

Een veelvoorkomende oorzaak is conditionele logica die op meerdere plaatsen op hetzelfde type
controleert:

```ts
class Auction {
  model: "english" | "dutch";

  placeBid(bid) {
    if (this.model === "english") { /* higher than current bid */ }
    else if (this.model === "dutch") { /* first bid wins */ }
  }

  determineWinner() {
    if (this.model === "english") { /* highest bid */ }
    else if (this.model === "dutch") { /* first bidder */ }
  }

  settle() {
    if (this.model === "english") { /* winner pays own bid */ }
    else if (this.model === "dutch") { /* winner pays clock price */ }
  }
}
```

Het gedrag van één type staat hierbij verspreid over meerdere methodes. Een nieuw type
toevoegen vereist een extra tak in elke methode die op het type controleert.

De gebruikelijke refactoring hiervoor is "Replace Conditional with Polymorphism": elke tak
wordt een eigen klasse die het gedrag zelf implementeert. De aanroepende code roept dan één
methode aan, en het juiste gedrag volgt uit het object. Dit mechanisme heet polymorfisme.

De term "code smell" werd bedacht door Kent Beck. Shotgun surgery en de refactoring
"Replace Conditional with Polymorphism" worden beschreven in *Refactoring: Improving the
Design of Existing Code* (1999) van Martin Fowler, geschreven samen met Kent Beck.

---

## Strategy pattern

Het Strategy pattern definieert een familie van algoritmen, kapselt elk ervan in in een
eigen klasse en maakt ze onderling uitwisselbaar. Het algoritme kan zo variëren onafhankelijk
van de code die het gebruikt.

Het patroon bestaat uit drie onderdelen:

| Onderdeel | Rol |
| --- | --- |
| Strategy (interface) | Legt vast welke methodes elke strategie aanbiedt |
| Concrete strategieën | Eén klasse per variant van het algoritme |
| Context | Gebruikt een strategie via de interface, zonder te weten welke |

```ts
interface AuctionModel {
  placeBid(bid: Bid): void;
  determineWinner(): Bid;
  settle(): Payment[];
}

class English implements AuctionModel { /* rules of the English auction */ }
class Dutch   implements AuctionModel { /* rules of the Dutch auction */ }

class Auction {
  constructor(private model: AuctionModel) {}
}
```

De context bevat een strategie in plaats van ervan over te erven. Dit principe staat bekend
als "composition over inheritance" en maakt het mogelijk de strategie te wisselen zonder de
context te wijzigen.

Alle concrete strategieën volgen dezelfde interface. Een nieuwe variant die gedrag vereist
dat de interface niet voorziet, leidt tot een wijziging van de interface en daarmee van alle
bestaande strategieën. Logica die in meerdere varianten gelijk is, wordt binnen dit patroon
niet automatisch gedeeld.

Het patroon is beschreven in *Design Patterns: Elements of Reusable Object-Oriented Software*
(1994) van Gamma, Helm, Johnson en Vlissides, ook bekend als de "Gang of Four". Daar staat
ook een andere naam voor het patroon vermeld: Policy.

---

## Policy-compositie

Bij policy-compositie wordt gedrag opgesplitst in kleine, afzonderlijke regels (policies),
elk met een eigen interface en één verantwoordelijkheid. Een volledig gedrag ontstaat door
een combinatie van zulke regels samen te stellen.

```ts
interface BidRule        { isValid(bid: Bid, auction: Auction): boolean; }
interface PriceRule      { determinePrice(bids: Bid[]): number; }
interface SettlementRule { settle(bids: Bid[], winner: Bid, price: number): Payment[]; }

class HigherThanPreviousBid  implements BidRule        { /* ... */ }
class OneSealedBidPerBidder  implements BidRule        { /* ... */ }
class OwnBid                 implements PriceRule      { /* ... */ }
class SecondHighestBid       implements PriceRule      { /* ... */ }
class OnlyWinnerPays         implements SettlementRule { /* ... */ }
class EveryonePays           implements SettlementRule { /* ... */ }

class AuctionModel {
  constructor(public bidRule: BidRule, public priceRule: PriceRule,
              public settlementRule: SettlementRule) {}
}

const english = new AuctionModel(new HigherThanPreviousBid(), new OwnBid(),           new OnlyWinnerPays());
const vickrey = new AuctionModel(new OneSealedBidPerBidder(), new SecondHighestBid(), new OnlyWinnerPays());
const allPay  = new AuctionModel(new OneSealedBidPerBidder(), new OwnBid(),           new EveryonePays());
```

De gebruikende code vraagt elke beslissing aan de bijhorende regel en controleert nergens
op het type:

```ts
class Auction {
  constructor(private model: AuctionModel) {}

  placeBid(bid: Bid) {
    if (!this.model.bidRule.isValid(bid, this)) throw new Error("Bid rejected");
  }
}
```

Een regel die in meerdere varianten voorkomt, bestaat maar één keer en wordt hergebruikt.
Een wijziging aan één soort regel raakt enkel de klassen van die soort. Daartegenover staan
een groter aantal kleine klassen en het risico op combinaties van regels die samen geen
zinvol geheel vormen.

"Policy" is in *Design Patterns* (1994) een andere naam voor het Strategy pattern.
Policy-compositie past dat patroon toe op meerdere kleine onderdelen in plaats van op één
geheel. Verwant zijn het Specification pattern van Eric Evans en Martin Fowler (1997), dat
bedrijfsregels als combineerbare objecten modelleert en ook beschreven wordt in Evans'
*Domain-Driven Design*, en het Interface Segregation Principle van Robert C. Martin, dat
meerdere kleine interfaces verkiest boven één grote.

---

## Plugin-architectuur met schema

Een plugin-architectuur bestaat uit een kern die functionaliteit laat toevoegen via
afzonderlijke uitbreidingen (plugins). De kern kent de plugins niet op voorhand. Plugins
melden zich aan bij een register, en de kern gebruikt ze via een vaste interface.

```ts
interface AuctionPlugin {
  id: string;
  name: string;
  settingsSchema: Schema;
  createAuction(settings): Auction;
}

library.register(englishPlugin);
library.register(vickreyPlugin);
```

Een schema beschrijft in gegevens welke instellingen een plugin verwacht, in plaats van dat
in code vast te leggen. JSON Schema is daarvoor een veelgebruikte standaard:

```json
{
  "startingPrice":  { "type": "number", "minimum": 0 },
  "priceDecrement": { "type": "number", "minimum": 1 },
  "stepInSeconds":  { "type": "integer" }
}
```

Hetzelfde schema kan zowel gebruikt worden om een invoerformulier automatisch op te bouwen
als om ingevulde waarden te valideren. Een nieuwe plugin met een eigen schema vereist dan
geen nieuw formulier en geen nieuwe validatiecode.

Het register maakt het ook mogelijk om per gebruiker of per organisatie een selectie van
beschikbare plugins bij te houden.

De plugin-architectuur legt niet vast hoe het gedrag binnen een plugin georganiseerd is.
Daarvoor kan elk ander patroon gebruikt worden.

Het Plugin pattern is opgenomen in *Patterns of Enterprise Application Architecture* van
Martin Fowler, in een hoofdstuk geschreven door David Rice en Matt Foemmel. Mark Richards
beschrijft de verwante microkernel-architectuur, ook "plug-in architecture" genoemd, waarbij
een kleine kern uitgebreid wordt met inplugbare componenten.

---

## Hexagonale architectuur

De hexagonale architectuur, ook bekend als "Ports and Adapters", plaatst de bedrijfslogica
in het midden van een applicatie en houdt ze los van de buitenwereld. Gebruikersinterface,
database en andere externe systemen bevinden zich aan de rand en zijn vervangbaar zonder dat
de bedrijfslogica verandert.

```
   Website / API          Database            WebSockets
        │                    │                    │
    [adapter]            [adapter]            [adapter]
        │                    │                    │
      (port)               (port)               (port)
        └──────────────┐     │     ┌──────────────┘
                   ┌───┴─────┴─────┴───┐
                   │      DOMAIN       │
                   │   auction rules   │
                   └───────────────────┘
```

De architectuur bestaat uit drie onderdelen:

| Onderdeel | Rol |
| --- | --- |
| Domein | De bedrijfsregels, zonder afhankelijkheid van database of framework |
| Port | Een interface die het domein zelf vastlegt voor wat het van buitenaf nodig heeft of aanbiedt |
| Adapter | Een concrete uitwerking van een port voor een specifieke technologie |

```ts
// port: defined by the domain
interface AuctionRepository {
  save(auction: Auction): void;
  find(id: string): Auction;
}

// adapter: concrete technology at the edge
class PostgresAuctionRepository implements AuctionRepository { /* ... */ }

// adapter for tests: no database
class InMemoryAuctionRepository implements AuctionRepository { /* ... */ }
```

Omdat het domein enkel van zijn eigen ports afhangt, kan het afzonderlijk gebouwd en getest
worden, bijvoorbeeld met een adapter die gegevens in het geheugen bewaart in plaats van in
een database.

De architectuur werd bedacht door Alistair Cockburn. Hij sprak er rond 1998 al over en gaf
het patroon in 2005 de naam "Ports and Adapters".

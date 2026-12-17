# Bronnen: principes en architectuurvarianten

Samenvattingen van wat de bronnen zeggen, telkens met link naar de bron.
Opgezocht op 17 december 2026.

---

## 1. Open/Closed-principe

Bronnen: [Robert C. Martin, The Open Closed Principle (2014)](https://blog.cleancoder.com/uncle-bob/2014/05/12/TheOpenClosedPrinciple.html) ·
[Robert C. Martin, The Open-Closed Principle (1996)](https://www.cs.utexas.edu/~downing/papers/OCP-1996.pdf) ·
[Wikipedia: Open–closed principle](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle)

- **Definitie:** software-eenheden (klassen, modules, functies) moeten open zijn voor
  uitbreiding, maar gesloten voor aanpassing (Wikipedia, Martin 1996).
- **Oorsprong:** Bertrand Meyer gaf het principe zijn naam in zijn boek *Object Oriented
  Software Construction* uit 1988 (Martin 2014, Wikipedia).
- **Kern volgens Martin:** het gedrag van een systeem moet uitgebreid kunnen worden zonder
  dat systeem aan te passen. Nieuw gedrag komt idealiter uit nieuwe code, met weinig of geen
  wijzigingen aan oude code (Martin 2014).
- **Twee betekenissen:** Meyer stelde uitbreiding via overerving van implementatie voor. In
  de jaren 1990 kreeg het principe een nieuwe invulling via abstracte interfaces met
  uitwisselbare implementaties, onder meer door Martins artikel uit 1996 (Wikipedia).
- **Waarom:** wanneer één wijziging leidt tot een cascade van wijzigingen in afhankelijke
  modules, wordt een ontwerp breekbaar en onvoorspelbaar (Martin 1996).
- **Plaats:** een van de vijf SOLID-principes van objectgeoriënteerd ontwerp (Wikipedia).

---

## 2. Code smells en shotgun surgery

Bronnen: [IBM: What are code smells?](https://www.ibm.com/think/topics/code-smells) ·
[Wikipedia: Code smell](https://en.wikipedia.org/wiki/Code_smell) ·
[Refactoring.Guru: Shotgun Surgery](https://refactoring.guru/smells/shotgun-surgery) ·
[Duke University: Code Smells Taxonomy](https://courses.cs.duke.edu/spring23/compsci308/resources/Code_Smells_Taxonomy.pdf)

- **Code smell:** de term werd bedacht door Kent Beck en bekend gemaakt in het boek
  *Refactoring: Improving the Design of Existing Code* (1999) dat hij samen met Martin Fowler
  schreef, in het hoofdstuk "Bad Smells in Code" (IBM).
- **Geen bewijs van een fout:** een smell is een aanwijzing dat er iets mis kan zijn, geen
  bewijs dat er al een probleem is. Ze is een aanleiding om te refactoren (Wikipedia).
- **Shotgun surgery:** één wijziging die tegelijk in meerdere klassen moet gebeuren
  (Wikipedia, Refactoring.Guru). Voorbeeld uit de Duke-cursus: veel klassen aanpassen wanneer
  de database van leverancier wisselt (Duke).
- **Tegenhanger:** "divergent change" is het omgekeerde: veel verschillende wijzigingen aan
  één klasse (Refactoring.Guru, Duke).

---

## 3. Replace Conditional with Polymorphism

Bronnen: [SourceMaking: Replace Conditional with Polymorphism](https://sourcemaking.com/replace-conditional-with-polymorphism) ·
[Refactoring.Guru: Replace Conditional with Polymorphism](https://refactoring.guru/replace-conditional-with-polymorphism) ·
[Eficode: Replace Conditional with Polymorphism](https://eficode.com/blog/advanced-testing-refactoring-techniques-3)

- **Herkomst:** een klassieke refactoring, voor het eerst beschreven in Fowlers *Refactoring*
  (Eficode).
- **Probleem:** een conditionele structuur die verschillende acties uitvoert afhankelijk van
  het type of de eigenschappen van een object (SourceMaking).
- **Oplossing:** subklassen maken die overeenkomen met de takken van de conditionele
  structuur. In elke subklasse komt een gedeelde methode met de code van de bijhorende tak.
  De conditionele structuur wordt vervangen door een aanroep van die methode (SourceMaking,
  Refactoring.Guru).

---

## 4. Strategy pattern

Bronnen: [Gamma e.a., Design Patterns, Strategy (MIT CSAIL)](https://people.csail.mit.edu/addy/pattern/pat5i.htm) ·
[InformIT: Design Patterns Explained, The Strategy Pattern](https://www.informit.com/articles/article.aspx?p=1398602&seqNum=4) ·
[University of Minnesota Duluth: Strategy](https://www.d.umn.edu/~gshute/cs5741/patterns/strategy.xhtml) ·
[Wikipedia: Strategy pattern](https://en.wikipedia.org/wiki/Strategy_pattern)

- **Doel volgens de Gang of Four:** een familie van algoritmen definiëren, elk ervan
  inkapselen en ze uitwisselbaar maken, zodat het algoritme kan variëren los van de code die
  het gebruikt (MIT CSAIL, InformIT).
- **Ook bekend als:** Policy (MIT CSAIL, Wikipedia).
- **Onderdelen:** een strategy-interface, concrete strategieën die die interface elk op hun
  eigen manier invullen, en een context die bepaalt wanneer de strategie aangeroepen wordt
  (UMN Duluth).
- **Gegevens doorgeven:** de context kan alle nodige informatie via parameters doorgeven
  ("push"), of de strategie kan zelf informatie opvragen bij de context ("pull") (UMN Duluth).
- **Compositie:** het patroon gebruikt compositie in plaats van overerving. Gedrag wordt niet
  geërfd maar ingekapseld achter interfaces (Wikipedia).
- **Nadeel:** zonder de code van elke variant te bekijken, is niet eenvoudig te zien hoe elk
  gedrag precies werkt (Wikipedia).

---

## 5. Specification pattern en policies

Bronnen: [Evans & Fowler, Specifications (1997)](https://martinfowler.com/apsupp/spec.pdf) ·
[PLoP 97: abstract Specifications](https://www.hillside.net/plop/plop97/abstracts/evans.txt) ·
[Wikipedia: Specification pattern](https://en.wikipedia.org/wiki/Specification_pattern) ·
[Apache Causeway: Specification pattern](https://causeway.apache.org/refguide/3.5.0/applib-classes/spec.html)

- **Probleem:** in het domeinmodel van bedrijfsapplicaties moet je vaak eisen aan een object
  stellen zonder naar dat object zelf te verwijzen, bijvoorbeeld om objecten te selecteren of
  te controleren of een object geschikt is (PLoP 97).
- **Oplossing:** een apart object dat zo'n eis beschrijft en zichzelf kan vergelijken met
  kandidaat-objecten en met andere specificaties (PLoP 97).
- **Kern:** de beschrijving van hoe een kandidaat moet voldoen, wordt gescheiden van de
  kandidaat zelf. Nuttig voor selectie, validatie en "bouwen op bestelling" (Evans & Fowler).
- **Combineerbaar:** bedrijfsregels kunnen opnieuw gecombineerd worden door ze met booleaanse
  logica aan elkaar te koppelen (Wikipedia). Programmeurs leveren de basiselementen en de
  manieren om ze te combineren, gebruikers stellen er later specificaties mee samen
  (Evans & Fowler).
- **Verband met Strategy:** een "Hard Coded Specification" implementeert de specificatie als
  stuk code, in wezen als een Strategy (Evans & Fowler).
- **Testbaarheid:** omdat een specificatie logica in een herbruikbare vorm inkapselt, is ze
  eenvoudig grondig te testen (Wikipedia).
- **Domain-Driven Design:** het patroon wordt vaak gebruikt in de context van Domain-Driven
  Design en staat beschreven in Eric Evans' boek *Domain Driven Design*, p. 224
  (Wikipedia, Apache Causeway).

---

## 6. Interface Segregation Principle

Bronnen: [Wikipedia: Interface segregation principle](https://en.wikipedia.org/wiki/Interface_segregation_principle) ·
[O'Reilly: Hands-On Dependency Injection, ISP](https://www.oreilly.com/library/view/hands-on-dependency-injection/9781789132762/90b7cf03-764d-4eef-9f88-94de4b166c04.xhtml)

- **Definitie:** geen code mag gedwongen worden afhankelijk te zijn van methodes die ze niet
  gebruikt (Wikipedia, O'Reilly, naar Robert C. Martin).
- **Werkwijze:** zeer grote interfaces worden opgesplitst in kleinere, specifiekere
  interfaces ("role interfaces"), zodat gebruikers alleen de methodes kennen die voor hen
  relevant zijn (Wikipedia).
- **Doel:** een systeem ontkoppeld houden, zodat het makkelijker te refactoren, aan te passen
  en opnieuw uit te rollen is (Wikipedia).
- **Herkomst:** opgesteld door Robert C. Martin tijdens advieswerk voor Xerox (Wikipedia).
  Een van de vijf SOLID-principes (Wikipedia).

---

## 7. Plugin pattern en microkernel-architectuur

Bronnen: [Martin Fowler, Plugin (PoEAA-catalogus)](https://martinfowler.com/eaaCatalog/plugin.html) ·
[Pearson: Patterns of Enterprise Application Architecture](https://pearson.com/store/p/patterns-of-enterprise-application-architecture/P200000009121/9780321127426) ·
[Mark Richards, Software Architecture Patterns, H3 (2015)](https://www.oreilly.com/library/view/software-architecture-patterns/9781491971437/ch03.html) ·
[Richards & Ford, Fundamentals of Software Architecture, H12 (2020)](https://www.oreilly.com/library/view/fundamentals-of-software/9781492043447/ch12.html) ·
[Richards & Ford, Fundamentals of Software Architecture 2e, H13 (2025)](https://www.oreilly.com/library/view/fundamentals-of-software/9781098175504/ch13.html) ·
[arXiv:2405.03619, §3.2.2](https://arxiv.org/pdf/2405.03619)

- **Plugin pattern:** koppelt klassen tijdens de configuratie in plaats van tijdens het
  compileren, met centrale configuratie tijdens de uitvoering (Fowler). Deel van *Patterns of
  Enterprise Application Architecture*, waarin het hoofdstuk Plugin geschreven is door David
  Rice en Matt Foemmel (Fowler, Pearson).
- **Microkernel-architectuur:** ook "plug-in architecture" genoemd. Extra functionaliteit
  wordt als plug-ins aan een kernapplicatie toegevoegd, wat uitbreidbaarheid en scheiding van
  functies oplevert (Richards 2015).
- **Kern:** de kern bevat alleen de minimale functionaliteit die nodig is om het systeem te
  laten werken. Voorbeeld: de Eclipse IDE, waarvan de kern een eenvoudige teksteditor is
  (Richards & Ford 2020).
- **Register:** een gebruikelijke manier waarop de kern beschikbare plug-ins herkent, is een
  plug-in-register met alle nodige informatie over de plug-ins (arXiv:2405.03619).
- **Gebruik bij variabele bedrijfsregels:** de stijl wordt ook gebruikt in domeinen die
  maatwerk vragen, zoals een verzekeraar met eigen regels per Amerikaanse staat of een
  internationale transporteur met wettelijke en logistieke variaties (Richards & Ford 2025).

---

## 8. JSON Schema

Bronnen: [IETF Internet-Draft: JSON Schema](https://datatracker.ietf.org/doc/html/draft-dusseault-json-schema-00) ·
[vue-json-schema-form](https://www.github.com/crickford/vue-json-schema-form) ·
[JSON Editor](https://github.com/SebT/json-editor)

- **Wat:** JSON Schema-documenten zijn JSON-documenten die andere JSON-documenten beschrijven
  en beperken. JSON Schema definieert onder meer validatie en documentatie van JSON-gegevens
  (IETF).
- **Formulieren:** bestaande bibliotheken nemen een JSON Schema en genereren er een
  HTML-formulier mee dat de gegevens verzamelt en valideert volgens het schema
  (vue-json-schema-form, JSON Editor).
- **Eén keer schrijven:** validatieregels worden één keer beschreven en zowel aan de
  clientkant als aan de serverkant gebruikt (vue-json-schema-form).

---

## 9. Hexagonale architectuur (Ports and Adapters)

Bronnen: [Wikipedia: Hexagonal architecture](https://en.wikipedia.org/wiki/Hexagonal_architecture_(software)) ·
[Interview met Alistair Cockburn (2020)](https://jmgarridopaz.github.io/content/interviewalistair.html) ·
[InfoQ: Exploring the Hexagonal Architecture](https://www.infoq.com/news/2014/10/exploring-hexagonal-architecture) ·
[Herberto Graça: Ports & Adapters Architecture](https://medium.com/the-software-architecture-chronicles/ports-adapters-architecture-d19f2d476eca) ·
[hexkit: Hexagonal Architecture](https://ghga-de.github.io/hexkit/arch_concepts/hexagonal_arch)

- **Herkomst:** bedacht door Alistair Cockburn om bekende structurele valkuilen in
  objectgeoriënteerd ontwerp te vermijden, zoals ongewenste afhankelijkheden tussen lagen en
  bedrijfslogica die vermengd raakt met code van de gebruikersinterface (Wikipedia).
- **Tijdlijn:** Cockburn sprak er rond 1998 al over (interview). In 2005 hernoemde hij het
  patroon tot "Ports and Adapters" (Wikipedia, interview). In april 2024 verscheen een boek
  over het onderwerp, samen met Juan Manuel Garrido de Paz (Wikipedia).
- **Doel volgens Cockburn:** een applicatie op dezelfde manier laten aansturen door
  gebruikers, programma's, geautomatiseerde tests of batchscripts, en ze ontwikkelen en testen
  los van de apparaten en databases waarmee ze uiteindelijk draait (Graça, naar Cockburn 2005).
- **Opbouw:** een duidelijke scheiding tussen het domeinmodel en de apparaten voor invoer en
  uitvoer. Buiten de ports ligt de laag van adapters: de technologie die invoer in een
  bepaald formaat ontvangt en uitvoer produceert (InfoQ).
- **Ports:** inkomende ports ("driving") en uitgaande ports ("driven"). Uitgaande ports zijn
  interfaces die de applicatie gebruikt om met externe systemen te werken (hexkit).
- **Adapters:** concrete implementaties van de ports die vertalen tussen de taal van het
  domein en de gebruikte technologie (hexkit).
- **De zes zijden:** het aantal zijden van de zeshoek heeft geen betekenis (InfoQ, hexkit).

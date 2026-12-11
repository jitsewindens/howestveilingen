# Bronnen: de gekozen veilingmodellen

Samenvattingen van wat de bronnen zeggen, telkens met link naar de bron. Per model staan
dezelfde onderwerpen. Waar de bron iets niet vermeldt, staat dat erbij.
Opgezocht op 11 december 2026.

---

## 1. Engelse veiling (ontwerpmodel)

Bronnen: [Wikipedia: English auction](https://en.wikipedia.org/wiki/English_auction) ·
[Wikipedia: Auction](https://en.wikipedia.org/wiki/Auction) ·
[EBSCO Research Starter](https://www.ebsco.com/research-starters/social-sciences-and-humanities/english-auction) ·
[Brown CSCI 1440: Ascending auctions](https://cs.brown.edu/courses/csci1440/lectures/fall-2025/ascending_auctions.pdf)

- **Verloop:** open veiling met stijgende prijs; bieders overbieden elkaar openlijk en elk
  nieuw bod moet hoger zijn dan het vorige. De hoogste bieder houdt het "staande bod" tot
  iemand hoger biedt. Meest gebruikte veilingvorm wereldwijd, fysiek en online (Wikipedia; EBSCO).
- **Instellingen:** de veilingmeester kondigt een openingsbod, startprijs of reserveprijs
  aan; de reserveprijs kan verborgen blijven. Er is een minimaal bodverschil, vaak groter bij
  hogere bedragen (Wikipedia).
- **Zichtbaarheid:** open; bieders zien wie er meedoet (of minstens dát er anderen meedoen)
  en welke biedingen er vallen. Volgens Brown vertrouwen bieders daardoor de uitkomst sneller
  dan bij gesloten biedingen (Wikipedia; Brown).
- **Einde:** de veiling sluit wanneer niemand het staande bod nog overbiedt binnen de tijd
  die de veilingmeester toelaat. Regels voor online veilingen met vaste eindtijd of
  anti-sniping vermeldt de bron niet (Wikipedia).
- **Winnaar en prijs:** de hoogste bieder wint en betaalt zijn eigen bod (Wikipedia).
- **Wie betaalt:** de winnaar; over verliezers zegt de bron niets (Wikipedia).
- **Als niemand biedt:** de veilingmeester kan de startprijs stapsgewijs verlagen, lagere
  biedingen toelaten of het stuk terugtrekken, afhankelijk van de regels van het veilinghuis
  (Wikipedia).
- **Varianten:** open-exit (wie uitstapt, kan niet terug), Schotse veiling (bieden binnen een
  vast tijdsvenster), kaarsveiling (onzeker eindmoment), Japanse veiling (prijs stijgt via een
  klok, bieders kiezen enkel wanneer ze uitstappen) (Wikipedia).

---

## 2. Nederlandse veiling (ontwerpmodel)

Bronnen: [Wikipedia: Dutch auction](https://en.wikipedia.org/wiki/Dutch_auction) ·
[PMC-artikel over Dutch auctions](https://pmc.ncbi.nlm.nih.gov/articles/PMC7704846) ·
[Corporate Finance Institute](https://corporatefinanceinstitute.com/resources/economics/dutch-auction/)

- **Verloop:** de prijs start hoog en daalt; de eerste bieder die de getoonde prijs
  aanvaardt, wint. Ook "klokveiling" genoemd. Gebruikt voor goederen die snel verkocht moeten
  worden, zoals bloemen en verse producten (Wikipedia).
- **Instellingen:** een startprijs boven wat de verkoper verwacht, een daling in stappen
  (voorbeeld in de bron: een auto die start op € 15.000 en telkens met € 1.000 zakt), en
  eventueel een reserveprijs waaronder de prijs niet daalt (Wikipedia).
- **Snelheid van de klok:** beïnvloedt de eindprijs; een snelle klok geeft lagere biedingen
  en minder opbrengst, een voldoende trage klok kan meer opbrengen dan een gesloten
  eerste-prijsveiling (Wikipedia; Katok & Kwasnica 2008, besproken in PMC).
- **Zichtbaarheid:** bieders zien elkaars biedingen niet, enkel de huidige prijs; de
  informatie staat op een klok of scherm (Wikipedia).
- **Einde:** zodra een bieder de huidige prijs aanvaardt; een verkoop vraagt nooit meer dan
  één bod. Wat er gebeurt als de reserveprijs bereikt wordt zonder koper, vermeldt de bron
  niet (Wikipedia).
- **Winnaar en prijs:** de eerste bieder die aanvaardt, wint en betaalt de prijs op dat
  moment (Wikipedia).
- **Wie betaalt:** enkel de winnaar (Wikipedia).
- **Opgelet:** in de financiële wereld betekent "Dutch auction" ook een veiling van veel
  identieke stukken tegen één uniforme prijs (bv. aandelen) (Corporate Finance Institute).

---

## 3. Vickrey-veiling (ontwerpmodel)

Bronnen: [Brown CSCI 1440: Second-price sealed-bid auctions](https://cs.brown.edu/courses/csci1440/lectures/2025/second_price_auctions.pdf) ·
[Wikipedia: Vickrey auction](https://en.wikipedia.org/wiki/Vickrey_auction) ·
[McAfee, Introduction to Economic Analysis, §20.4](https://saylordotorg.github.io/text_introduction-to-economic-analysis/s21-04-vickrey-auction.html)

- **Verloop:** gesloten veiling; elke bieder dient een geheim bod in (Brown; Wikipedia).
- **Instellingen:** een reserveprijs (minimum waaronder niet verkocht wordt) is geen deel van
  de basisregels, maar een mogelijke uitbreiding die de opbrengst kan verhogen (Wikipedia).
- **Zichtbaarheid:** bieders kennen elkaars biedingen niet (Wikipedia).
- **Einde:** wanneer het bieden sluit, vermeldt de bron niet (Wikipedia).
- **Winnaar en prijs:** het hoogste bod wint, maar de winnaar betaalt het tweede hoogste bod
  (Brown; Wikipedia).
- **Gelijk bod:** bij een gelijk hoogste bod wordt willekeurig één winnaar gekozen (Brown).
- **Wie betaalt:** enkel de winnaar (Brown).
- **Strategie:** je echte waarde bieden is altijd de beste keuze, ongeacht wat anderen doen
  (Brown).
- **Geschiedenis en praktijk:** academisch beschreven door William Vickrey in 1961, al eerder
  gebruikt door postzegelverzamelaars (Wikipedia). eBay werkt in de kern als een Vickrey-veiling
  die over tijd loopt: de getoonde prijs is het tweede hoogste bod plus een bodverhoging (McAfee).

---

## 4. All-pay-veiling (testmodel)

Bronnen: [Wikipedia: All-pay auction](https://en.wikipedia.org/wiki/All-pay_auction) ·
[Survey, arXiv:1602.03277, §3.2.4](https://arxiv.org/pdf/1602.03277) ·
[arXiv:1108.2018](https://arxiv.org/pdf/1108.2018)

- **Verloop:** elke bieder dient een bod in op basis van zijn eigen waardering (Wikipedia);
  in de basisvorm in een gesloten envelop (arXiv:1602.03277).
- **Zichtbaarheid:** de Wikipedia-bron zegt niet expliciet of de veiling open of gesloten
  is; de survey beschrijft gesloten enveloppen (Wikipedia; arXiv:1602.03277).
- **Winnaar en prijs:** de hoogste bieder wint (Wikipedia).
- **Wie betaalt:** iedere bieder betaalt zijn bod, ook wie verliest; niemand krijgt zijn
  geld terug (Wikipedia; arXiv:1602.03277).
- **Gelijk bod:** geen algemene regel in de bron (Wikipedia).
- **Varianten:**
  - Tullock-veiling: iedereen biedt, winnaar én verliezers betalen hun bod (Wikipedia).
  - Dollar-veiling: enkel de twee hoogste bieders betalen hun bod; voorbeelden zijn
    veilingen met biedkosten en "penny raffles" (Wikipedia).
  - War of attrition: alle bieders betalen enkel het laagste bod (Wikipedia).
- **Gebruik:** vooral een theoretisch model voor wedstrijden, lobbyen, politieke campagnes,
  R&D-wedlopen en crowdsourcing; in de praktijk o.a. in een Poolse tv-quiz
  (Wikipedia; arXiv:1602.03277; arXiv:1108.2018).

---

## 5. Kaarsveiling (optioneel tweede testmodel)

Bronnen: [Wikipedia: Candle auction](https://en.wikipedia.org/wiki/Candle_auction) ·
[Web3 Foundation Research: parachain experiment](https://research.parity.io/Polkadot/economics/parachain-experiment) ·
[Polkadot forum: recap on candle auctions](https://forum.polkadot.network/t/research-digest-a-recap-on-candle-auctions/11813)

- **Verloop:** open bieden zoals bij een Engelse veiling, zolang een of twee kaarsen branden;
  populair in de 17e en 18e eeuw (Wikipedia).
- **Einde:** wanneer de kaars uitgaat; omdat niemand dat moment kent, kan niemand een bod op
  de laatste seconde timen. Soms werd de kaars vervangen door een ander onvoorspelbaar proces
  (Wikipedia).
- **Moderne variant:** bieden tijdens een vast venster, waarna achteraf willekeurig het
  eindmoment bepaald wordt; wie op dat moment leidt, wint en betaalt zijn bod. Gebruikt in de
  Polkadot-veilingen (2021–2024) (Polkadot forum; Web3 Foundation).
- **Online:** een door de computer willekeurig gekozen eindtijd wordt gebruikt om "sniping"
  te ontmoedigen; volgens onderzoek (Füllbrunn & Sadrieh, 2012) bieden deelnemers daardoor van
  bij het begin serieus (Wikipedia).
- **Franse notariële variant:** valt het bieden stil, dan worden twee kleine kaarsjes van
  ongeveer 30 seconden aangestoken; komt er geen bod meer, dan wint het laatste bod. Een nieuw
  bod start de procedure opnieuw (Wikipedia).
- **Winnaar en prijs:** de bieder die leidt op het eindmoment, betaalt zijn bod
  (Polkadot forum; Web3 Foundation). De Wikipedia-bron vermeldt de prijs niet expliciet.
- **Wie betaalt:** enkel de winnaar (Web3 Foundation: "pay-as-bid").

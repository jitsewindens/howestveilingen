# Bronnen: de gekozen veilingmodellen

Samenvattingen van wat de bronnen zeggen, telkens met link naar de bron. Opgezocht op 11 december 2026.

> **Let op bij gebruik in de thesis:** Wikipedia en websites zijn goed om te starten, maar
> citeer in de thesis bij voorkeur de academische bronnen (cursusnota's van universiteiten,
> handboeken, papers) en de originele publicaties die zij noemen (bv. Vickrey, 1961).

---

## 1. Engelse veiling (ontwerpmodel)

**Hoe het werkt volgens de bronnen**
- Een open veiling met stijgende prijs: de veilingmeester start met een openingsbod of
  startprijs, en bieders overbieden elkaar openlijk; elk nieuw bod moet hoger zijn dan het
  vorige ([Wikipedia: English auction](https://en.wikipedia.org/wiki/English_auction);
  [Wikipedia: Auction](https://en.wikipedia.org/wiki/Auction)).
- Het is de meest gebruikte veilingvorm wereldwijd, zowel fysiek als online; de hoogste
  bieder krijgt het goed ([EBSCO Research Starter: English auction](https://www.ebsco.com/research-starters/social-sciences-and-humanities/english-auction)).
- Het formaat is transparant: bieders zien wie er meedoet en welke biedingen er vallen.
  Volgens cursusnota's van Brown University is dat een reden waarom veilinghuizen dit formaat
  verkiezen boven gesloten biedingen: bieders vertrouwen de uitkomst sneller
  ([Brown CSCI 1440: Ascending auctions](https://cs.brown.edu/courses/csci1440/lectures/fall-2025/ascending_auctions.pdf)).


---

## 2. Nederlandse veiling (ontwerpmodel)

**Hoe het werkt volgens de bronnen**
- De prijs start hoog en daalt stap voor stap; de eerste bieder die de getoonde prijs
  aanvaardt, wint tegen die prijs. Ook "klokveiling" genoemd
  ([Wikipedia: Dutch auction](https://en.wikipedia.org/wiki/Dutch_auction)).
- Gebruikt voor goederen die snel verkocht moeten worden, zoals bloemen en verse producten;
  een verkoop vraagt nooit meer dan één bod
  ([Wikipedia: Dutch auction](https://en.wikipedia.org/wiki/Dutch_auction)).
- De snelheid waarmee de prijs daalt beïnvloedt de eindprijs: een snellere klok geeft lagere
  prijzen (Katok & Kwasnica, 2008, besproken in
  [PMC-artikel over Dutch auctions](https://pmc.ncbi.nlm.nih.gov/articles/PMC7704846)).
- **Opgelet:** de term "Dutch auction" wordt ook gebruikt voor een veiling van meerdere
  identieke stukken met één uniforme prijs (bv. aandelen-IPO's)
  ([Corporate Finance Institute](https://corporatefinanceinstitute.com/resources/economics/dutch-auction/)).
  In deze thesis bedoelen we de klokveiling met één stuk.


---

## 3. Vickrey-veiling (ontwerpmodel)

**Hoe het werkt volgens de bronnen**
- Gesloten veiling: elke bieder dient één geheim bod in; het hoogste bod wint, maar de
  winnaar betaalt het tweede hoogste bod. Bij een gelijk hoogste bod wordt willekeurig één
  winnaar gekozen ([Brown CSCI 1440: Second-price sealed-bid auctions](https://cs.brown.edu/courses/csci1440/lectures/2025/second_price_auctions.pdf)).
- Het loont om je echte waarde te bieden, ongeacht wat anderen doen ("dominante strategie")
  ([Brown CSCI 1440](https://cs.brown.edu/courses/csci1440/lectures/2025/second_price_auctions.pdf)).
- Academisch beschreven door William Vickrey in 1961, maar al eerder gebruikt door
  postzegelverzamelaars ([Wikipedia: Vickrey auction](https://en.wikipedia.org/wiki/Vickrey_auction)).
- eBay werkt in de kern als een Vickrey-veiling die over tijd loopt: de getoonde prijs is
  het tweede hoogste bod plus een bodverhoging
  ([McAfee, Introduction to Economic Analysis, §20.4](https://saylordotorg.github.io/text_introduction-to-economic-analysis/s21-04-vickrey-auction.html)).


---

## 4. All-pay-veiling (testmodel)

**Hoe het werkt volgens de bronnen**
- Elke bieder betaalt zijn bod, ook wie verliest; het goed gaat naar de hoogste bieder
  ([Wikipedia: All-pay auction](https://en.wikipedia.org/wiki/All-pay_auction)).
- In de basisvorm stopt elke bieder zijn bod in een gesloten envelop; de hoogste wint en
  alle biedingen zijn verloren, niemand krijgt zijn geld terug. Het model wordt gebruikt
  voor wedstrijden en crowdsourcing ([Survey, arXiv:1602.03277, §3.2.4](https://arxiv.org/pdf/1602.03277)).
- Vooral een theoretisch model in de speltheorie, met toepassingen zoals lobbyen,
  politieke campagnes en R&D-wedlopen ([arXiv:1108.2018](https://arxiv.org/pdf/1108.2018)).


---

## 5. Kaarsveiling (optioneel tweede testmodel)

**Hoe het werkt volgens de bronnen**
- Een variant van de Engelse veiling: er wordt geboden zolang een kaars brandt; populair in
  de 17e en 18e eeuw en nog gebruikt bij sommige vastgoedveilingen in Frankrijk
  ([Wikipedia: Candle auction](https://en.wikipedia.org/wiki/Candle_auction)).
- Het kenmerk is een willekeurig eindmoment, wat bieders aanzet om vroeg en serieus te
  bieden ([Web3 Foundation Research: parachain experiment](https://research.parity.io/Polkadot/economics/parachain-experiment)).
- Moderne versie: biedingen tijdens een vast venster, waarna achteraf willekeurig het
  eindmoment bepaald wordt; wie op dat moment leidt, wint en betaalt zijn bod. Gebruikt in
  de Polkadot-veilingen (2021–2024)
  ([Polkadot forum: recap on candle auctions](https://forum.polkadot.network/t/research-digest-a-recap-on-candle-auctions/11813)).
- Een gemoderniseerde kaarsveiling wordt in sommige online veilingen gebruikt tegen
  "sniping" ([Wikipedia: Candle auction](https://en.wikipedia.org/wiki/Candle_auction)).

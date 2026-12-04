---
kategoria: vulnerabilities
tunnisteet: [jera, wolfssl, agentic-attack, mcp-malware, perplexity, post-quantum, sisafrica]
gmail_aihe: "JERA power company hacked ⚡, Osaic Wealth 3.3M breach 💰, 251 WolfSSL advisories 🐺"
lahettaja: dan@tldrnewsletter.com
paivamaara: 2026-12-04
---

# TLDR Information Security 2026-12-04

- **251 wolfSSL-haavoittuvuusilmoitusta**: ByteRay julkaisi 251 ilmoitusta (6 kriittistä, 40 korkeaa) wolfSSL TLS-kirjastoon, jota käytetään miljardissa laitteessa. Pahimmat: esiautentikoinnin keon ylivuoto DH-kättelyssä, paikkamerkki-RNG joka antoi kaikille laitteille samat avaimet, ja istuntoticketit jotka ohittivat keskinäisen TLS-todennuksen. Puolustajien kannattaa auditoida build-optiot, tarkistaa lokit varoituksista "write a real random seed" ja kiertää affected-avaimet.
- **Agenttipohjainen hyökkäys maksualustoihin**: SOCRadar löysi paljastuneen palvelimen, jossa oli 737 793 korttinumeroa (184 965 CVV-koodilla). Hyökkääjät käyttivät Strix- ja Cairn-tekoälyagetteja 26 maksupalveluntarjoajan kokeiluun n. 3 dollarin kustannuksella per kohde; kahdeksan organisaatiota vauroitui.
- **MCP-huijaus levittää Beretta-varastajaa**: MIOU-ryhmä pystytti 36 GitHub-repositoriota esiintyvinä trading-työkaluina. Kloonaus ja lisääminen Claudeen/Cursor/Clineen käynnistää Beretta-stealerin ja leikepöydän kaappaajan ennen ensimmäistäkään työkalukutsua; kohde 105 Chrome-lompakkolaajennusta ja 40 työpöytälompakkoa. GitHub poisti 17 repoa, 19 jäi ennalleen.
- **Perplexity torjui autonomisen AI-hyökkäjän**: Hyökkääjä käytti Cairn-agenttia, 40+ heittotiliä ja ~290 proxya AWS-tunnisteiden metsästykseen (SSRF, S3-avainten arvaus, 28 000 API-reitin sweepaus). Perplexityn fetcher estää yksityiset ja link-local-osoitteet jokaisella yhteydellä, mikä torjui hyökkäyksen.
- **JERA-hakkeri ja Osaic Wealth -vuoto**: Japanin suurin energiantuottaja JERA palasti luvattoman datakäytön (kumppanitiedot, sähköpostiosoitteet, ei maksutietoja, ei toiminnallista vaikutusta). Osaic Wealthin tietomurto koskee 3,3 miljoonaa henkilöä ja paljasti sosiaaliturvatunnuksia.
- **NSA/CISA/ONCD-yhteislausuma kryptosta**: Viranomaiset myöntävät tekoälylaboratorioiden raportoineen nykyistä kryptografiaa koskevia havaintoja, mutta katsovat ettei välitöntä laajaa uhkaa ole. Pioneer 14412:n jälkeinen kovennus kiihtyy.
- **UK valmistelee lunnaskieltoa**: Britannia aikoo kieltää julkisesti rahoitetuilta toimijoilta ja kriittiseltä infrastruktuurilta lunnas- ja kiristysmaksujen maksamisen.

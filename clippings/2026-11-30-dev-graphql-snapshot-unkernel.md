---
pvm: 2026-11-30
lahettaja: dan@tldrnewsletter.com (TLDR Dev)
kategoria: ai_news
tunnisteet: [graphql, hive, claude-code, ai-suunnittelu, failover, vercel-eve, wasm, unkernel]
---

# TLDR Dev 30.11.2026

- **Hiven GraphQL-skeemasilkki 200x nopeammaksi:** Binäärisnapshot korvasi pyyntökohtaisen parsinnan; 20 MB supergraphilla sivun lataus putosi 1,86 sekunnista 8,7 millisekuntiin ja heap-käyttö 248 MB:stä 2,4 MB:een.
- **Claude Code ja prompttien vaikutus:** 295 istunnon kokeessa malli käytti enemmän vuoroja, kun promptissa muutettiin tulosteen käyttötapaa; nanoGPT-tehtävissä tulos oli vakaa, isommassa GPU-tehtävässä laatuero jäi epäselväksi.
- **Claude löysi kääpiöplaneettakandidaatin:** Malli huomasi bugia kiertoratan sovitusohjelmassa, mikä auttoi yhdistämään Rubin-observatorion havainnon 13 vanhempaan kuvaan (12 vuoden span).
- **AI-suunnittelu tasoittaa webbiä:** Yhden lauseen AI-generoidut designit toistavat samoja kuviota; lähde sisällöstä ja brändistä ja käytä AI:ta toistuvaan työhön.
- **Vercel Eve 1.6:** Agenttikehyksen evalit voivat nyt alkaa kiinteästä keskusteluhistoriasta ilman aiempien vuorojen uudelleenmaksettua.
- **Failoveria kannattaa käyttää usein:** Tuotantoliikenteen siirto rutiininomaisesti deployien yhteydessä harjoittaa samoja tunnuksia ja verkkopolkuja, joita standby tarvitsee oikeassa katkoksessa.
- **Unkernel:** Linux-kernel käännetään WebAssemblyksi ja muuttamaton ARM64-käyttöjärjestelmä boottautuu selainvälilehdessä.

Gmail-aihe: Faster GraphQL schema loading ⚡, why websites look alike 🎨, Linux in a browser tab 💻

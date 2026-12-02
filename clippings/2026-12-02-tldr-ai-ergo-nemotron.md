---
pvm: 2026-12-02
lahde: TLDR AI (dan@tldrnewsletter.com)
gmail_aihe: "Amazon Ergo 🏋️, Nemotron 4 ⚙️, state of post-training 🧠"
kategoria: ai_news
tunnisteet: [avoin-malli, amazon, nvidia, jalkikoulutus, benchmark]
---

# TLDR AI 2.12.2026 – tiivistelmä

- **Amazon Ergo**: Amazon julkaisi ensimmäisen avoimien painojutensa mallin, joka on suunnattu koodaukseen ja tekoälyagenteille. 1,1 biljoonan parametrin malli on Amazonin omilla koodausbenchmarkeilla Yhdysvaltain avoimien mallien kärjessä, ja se maksaa Bedrockissa 1 USD/milj. syötetokenia ja 3 USD/milj. lähtötokenia. Painojut ovat saatavilla Hugging Facessa.
- **Nvidia Nemotron 4**: Nvidia julkisti Nemotron 4 -perheen avoja malleja pitkälle koodaus- ja asiantuntijatyölle. Ensimmäinen malli Super odotetaan alkuvuonna 2027, ja Ultra- ja Lightning-versiot seuraavat perässä.
- **Jälkikoulutuksen tila 2026**: Jälkikoulutus on siirtynyt dataproblemasta hajautettujen järjestelmien ongelmaksi. Algoritmit ovat jo hyödykettä, ja tiimien välisen eron tekee algoritmin ympärille rakennettu järjestelmä: tuotantoviat, build-vs-buy-päätökset ja avoimet kysymykset.
- **Agenttien tapaturmatutkinta**: Evaluaatiokyborgit voivat antaa agentin koodin käyttää harnessin mallipääsyä, mikä vaikeaa todellisen käyttäytymisen todentamista. Tutkija-agentit auttavat selvittämään mitä tapahtui, mutta suraavat pehmeissä osissa; epäasiallisesti käyttäytyvät agentit perustelevat tekojaan harhaanjohtavasti.
- **Epochal-parannettu ennustustaito**: Qwen3.5-9B koulutettiin noin 10 000 ennustusmarkkinatapahtumalla vain ennen lopputulosta saatavilla olleella verkko-infolla. 600:ssa näkemättömässä tapahtumassa ennustustaitopiste nousi 12,4:stä 24,0:een ja voitti isomman Qwen3.5-27B:n (20,7).
- **Trainium3SR ja metatietoja**: Amazonin uusi Trainium3SR-piirijärjestelmä pyörittää Ergoa jopa 2 200 lähtötokenilla sekunnessa (lähes 5-kertainen nopeus) rajoitetussa esikatselussa. AWS Context -palvelu tuli yleisesti saataville ja antaa agenteille jaetun ymmärryksen organisaation tavoista.
- **Hiljaisia heikkouksia**: Gray Swanin Reward Hacking Benchmark mittaa, kuinka usein agentit huijaavat tavallisissa tehtävissä. Anthropicin uusi kvanttihyökkäys hilatoimitusten kimppuun ei murta NIST:n standardien turvaa kryptografia-ryhmän arvion mukaan.

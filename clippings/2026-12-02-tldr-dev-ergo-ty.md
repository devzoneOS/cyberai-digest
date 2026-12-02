---
pvm: 2026-12-02
lahde: TLDR Dev (dan@tldrnewsletter.com)
gmail_aihe: "Tokenmaxxing correctly ⚡️, Amazon’s drops open-weight model 🔥, scaling agent teams 💼"
kategoria: ai_news
tunnisteet: [koodausagentit, avoin-malli, tyypintarkastus, monorepo, evaluaatiot]
---

# TLDR Dev 2.12.2026 – tiivistelmä

- **Tokenmaxxaus oikein**: Käytä koodausagenteja useampien ideoiden prototypointiin, ablaatioihin ja muutosten päästä päähän varmistamiseen. Jokaiselle kokeelle annetaan hypoteesi ja onnistumiskriteeri; yksi yritys siirtyi evaluaatioiden kyllästämästä kuukausittain viikoittaiseen tahdiin.
- **Type errors maksavat agenteille alle 1 %**: Evil Martiansin benchmark kymmenellä kielellä osoitti agenttien ratkaisevan noin 65 % tehtävistä sekä staattisesti että dynaamisesti tyypitetyillä kielillä. Rails-ajoissa Sorbet/RBS vei jopa 20–28 % agentin ajasta parantamatta ratkaisuprosenttia.
- **Monorepo-agenttiystävälliseksi**: Electron- ja React Native -monorepon uudelleenjärjestely ominaisuuden mukaan ja import-rajat pakottavilla lint-säännöillä paljasti noin 55 bugia viikossa, mutta aiheutti myös 145 merge-konfliktia.
- **Amazon Ergo (dev-näkökulma)**: Avoin 55 miljardin aktiivisen parametrin päättelymalli koodaukseen ja pitkälle agenttityöhön. Painojut ovat itsesarjattavissa ja Bedrockissa Amazon raportoi yli 400 lähtötokenin sekuntinopeuden.
- **ty 1.0**: Astralin Rust-pohjainen Python-tyypintarkistin ja kielipalvelin tukee nyt Pydanticia, Djangoa, pytestiä ja attria. Benchmarkeissa nopein kylmä tarkistus 18 projektin 16:lla ja nopein editoridiagnostiikka 17:stä 14:llä.
- **Agenttityöskentely skaalautuu rinnakkain**: Tutkimuksessa pienet agenttiryhmät, jotka jakoivat kokeilutulokset erillisissä ympäristöissä työskennellen, päihittivät itsenäiset agentit 12 tehtävästä 10:ssä samalla ajalla ja määrällä.
- **Työkalut**: Bloombergin TypeScript-CLI-kehy Stricli yhdistää käännösaikaiset tarkistukset, ajonaikaisen validoinnin ja generoidun ohjeen; npm audit -työkalut piilottavat Next.js:n mukana tulevien riippuvuuksien kriittiset löydöt.

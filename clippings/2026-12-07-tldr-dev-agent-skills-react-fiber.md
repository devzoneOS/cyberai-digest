# Frameworks need agent skills 🧰, How React Fiber works ⚛️, UI slop gets a name 🎨

- **Päivämäärä:** 2026-12-07
- **Lähde:** TLDR Newsletter (dan@tldrnewsletter.com)
- **Kategoria:** ai_news
- **Tunnisteet:** ohjelmistokehitys, koodausagentit, agent-skills, react, webmcp, design-systems, ember, tablesdb
- **Gmail-aihe:** Frameworks need agent skills 🧰, How React Fiber works ⚛️, UI slop gets a name 🎨

## Keskeiset uutiset

**Jokaisen frameworkin pitäisi toimittaa agenttitaidot**: Flavio Copesin mukaan koodausagentit kirjoittavat yhä Astro 4- ja 5-tyylisiä ratkaisuja Astro 7-sovelluksiin, koska dokumentaatio ei yksin riitä. Laravelin mukana toimitettavat agent-skills ja versioidut ohjeet saivat agentin lukemaan oppaat helper-skriptin kautta, kun ilman niitä agentti grepäsi raakaa lähdekoodia.

**Claude Code -harness hookeilla ja testeillä**: Pitkissä monisessio-tehtävissä malli voi kadottaa vaatimukset tai väittää onnistuneensa ajamatta testejä. Artikkeli rakentaa seitsemänkerroksisen harnessin: tallennettu suunnitelma, projektisäännöt, edit-guard-hookit, virstanpylväistaulu, stop-hook, varmistus-subagentti ja ihmisen hyväksyntä.

**WebMCP ei näy Event Timing -rajapinnassa**: Chrome 158:n kokeelliset sivun työkalukutsut jättivät 110 testissä nolla merkintää Event Timingiin, vaikka ne loivat noin 200 ms pitkiä frameja. Kirjoittaja vaatii selaimia linkittämään agenttityön INP-mittaukseen, jotta todellinen käyttäjämonitorointi erottaa agentit ihmisistä.

**Miten React Fiber toimii**: Päivitys kulkee trigger-, render- ja commit-vaiheiden läpi; render rakentaa work-in-progress-fiberpuun syvyyssuunnassa ja commit soveltaa sen DOM:iin synkronisesti. Fiberin ydin on katkaistava renderöinti, jossa lanes ja perusjono toistavat ohitetut päivitykset järjestyksessä.

**LLM-UI:n hajuja vastaan**: LLM rakentamat käyttöliittymät ajautuvat tutorial-ajan keskiarvoon: purple-gradientja, glassmorphismia ja pönteleviä badgeja. Oppaan testi: jos koriste ei kommunikoi tilaa tai ohjaa huomiota, se pitää poistaa.

**Ember 7.4 ja TablesDB:n joinit**: Ember 7.4 on LTS-kandidaatti, nostaa vähimmäisselaimet ensi kertaa sitten 6.0:n ja nopeuttaa renderöintiä noin 4 %. Appwrite TablesDB lisää Query.join-muodot ja palvelinpuolen aggregoinnit yhteen pyyntöön asti.

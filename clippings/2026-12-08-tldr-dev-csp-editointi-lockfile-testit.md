---
kategoria: cyber_news
pvm: 2026-12-08
lahde: TLDR Dev (dan@tldrnewsletter.com)
tunnisteet: [csp, magecart, github-spam, lockfile, mutant-testaus, koodausagentit]
gmail_aihe: "SVGs take arguments now 🎨, lockfiles fight back 🔒, your tests might be slop 🧪"
---

# TLDR Dev 2026-12-08

- **Hyökkääjät eivät poista CSP:tä vaan muokkaavat sitä**: Magecart-korttiskimmeri Magento-kaupoissa jättää Content Security Policyn paikoilleen ja lisää omat verkkotunnuksensa sallittuihin isäntiin. Report URI löysi 62 saastunut kauppaa; Kannattaa pitää tunnettu hyvä kopio CSP:stä ja hälyttää, kun isäntä tai direktiivi lisätään.
- **GitHub tarvitsee kolektiiviset moderointi-systeemit**: LLM-generoidut pull request -roskaposti kasvaa, ja porttikesto koskee vain yhtä tiliä tai organisaatiota, jolloin estetty roskapostittaja jatkaa muissa organisaatioissa. Ylläpitäjien pitäisi voida jakaa moderointipäätöksiä ja soveltaa niitä useisiin repoihin kerralla.
- **Lockfilet ansaitsevat puolustuksen**: ne takaavat identtiset asennukset palvelimilla ja CI:ssä, turvalliset rollbackit ja hotfixit sekä tarkan historiasi versiomuutoksista. Tärkeintä on itse päättää, milloin riippuvuudet muuttuvat.
- **Ovatko testisi sloppia?** Koodausagentit nostavat kattavuuden 90-95 %:iin, mutta mutanttitestaus paljasti, että agentit karsivat selvinneet mutantit 566:sta 110:een hintana 11 938 riviä uusia Go-testejä.
- **SVG:t ottavat vastaan argumentteja**: CSS-ympäristömuuttujien välitys ulkoisille SVG:ille tuo stylettelyn img-tageissa, mutta tuki on varhainen (Firefox Nightly edellä).
- **Copilot Fusion yleisesti saatavilla**: valitsee mallit ja päättelytason joka vuorossa ja rankataan koodausagenttien kärjessä noin kolmanneksella kustannuksella.

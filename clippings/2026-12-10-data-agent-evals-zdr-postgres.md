# TLDR Data 2026-12-10: Agenttien arviointi, ZDR-päättely, Postgres 19

**Kategoria:** ai_news
**Tunnisteet:** #ai-agents #evals #zero-data-retention #privacy #postgres #data-engineering #memory
**Gmail-aihe:** Grab’s Analytics Agent Exam 🎓, How Uber Tests Skills 🧪, How Netflix Measures Lift 👻
**Lähde:** dan@tldrnewsletter.com (TLDR Data), 2026-12-10

## Tiivistelmät

- **Grab arvioi analytics-agenttiaan kokeella.** Kysymykset kirjoittavat aihealueiden omistavat analyytikot, ja jokainen kysymys nimeää lähteen, taulun, suodattimet ja arvon; jokainen virhe menee korjaajalleen. Oikeellisuus nousi 15,1 %:sta 91,4 %:iin neljässä kuukaudessa.
- **Uber testaa agenttitaitoja sokkotestillä.** Sama kehote ajetaan taidon kanssa ja ilman, ja tuomari valitsee paremman vastauksen sokkona. Data warehouse -kyselytaidon kanssa vastaukset voittivat 87 % vertailuista, ja ilman taitoa ajot tekivät 13 % enemmän työkalukutsuja ja kuusinkertaisesti virheitä.
- **Formalisti verifioitu ZDR-tekoälypäättely.** Confine yhdistää turvalaitteiston ja matemaattiset todistukset, jotta asiakas voi varmistaa zero-data-retention-takuut ennen yksityisten kehotteiden lähettämistä. Verity-prototyyppi todistaa, että Qwen ajaa hyväksytyn laskennan, ja Bastion todistaa, ettei muuntamaton Llama-moottori voi kirjoittaa tiedostoja tai verkkoon.
- **Bitter lesson agenttimuistille.** Hatcheryn mukaan agentit, jotka käyttävät SQL- ja fulltext-hakua raakoissa tapahtumalokeissa, vastasivat tai ohittivat erikoistuneet muistijärjestelmät benchmarkeissa. Taustayhteenvedot auttoivat pieniä malleja, mutta vahvoille malleille lisäarvo oli pieni.
- **Wix DBA-tiimi skaalasi osaamistaan tekoälyavustajalla.** Pieni tiimi tuki satoja tuotantotietokantaklustereita vain luku -avustajalla, joka hoitaa terveystarkistukset ja incident-triage ilman suoraa automaatio-oikeutta.
- **Postgres 19 REPACK (CONCURRENTLY) benchmarkissa.** Sisäänrakennettu tapahtumien uudelleenpakkaus tiivistää tauluja käytön aikana ja oli 17 kertaa pg_repackia nopeampi PostgresAI:n raskaimmassa kirjoitusbenchissä. I/O-throttlingia ei ole, ja pitkä kysely voi estää lopullisen taulun vaihdon.
- **Hugging Facen recall-eval.** Benchmarkissa on 676 kysymystä, joilla testataan, löytävätkö agenttien muistityökalut vastaukset todellisista koodausagenttisessioista. Koodaussessioissa BM25:n top-30 jättää vastauksen löytymättä 19-33 %:ssa kysymyksistä.
- **pgEdge ColdFront 1.0.** Postgresiin tulee kirjoitettava kylmätaso: kylmät rivit siirtyvät Apache Icebergiin, mutta kyselyt ja kirjoitukset menevät edelleen yhden taulun kautta.

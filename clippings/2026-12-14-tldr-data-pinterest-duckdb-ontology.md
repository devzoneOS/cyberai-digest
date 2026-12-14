---
kategoria: ai_news
pvm: 2026-12-14
lahde: TLDR Data
gmail_aihe: "Inside Pinterest's AI Analyst 📌, DuckDB vs. Athena 🦆, Ontology Anything 🔗"
tunnisteet: [pinterest, data-agentit, duckdb, athena, netflix, kafka, focou, finops, tietämysgrafi]
---

# TLDR Data 14.12.2026

- **Pinterestin sisäinen data-analystiagentti** kerää ensin liiketoimintakontekstin ennen kyselyitä, näyttää jokaisen SQL- ja Python-vaiheen katselmointiin ja pakottaa osiofiltrit. Ensikäytön tarkkuus 88 %.
- **DuckDB Scales päihitti Athenan v3:n isossa testissä**: 316 GB TPC-DS Parquet -aggregointi keskimäärin 14,6 sekunnissa vs. Athenan 19,2 sekuntia; DuckDB käytti jopa 16 DPU:t.
- **Netflix siirsi mallien inferenssin yhtenäiseen Triton-palveluun Open Inference Protocolilla**: vanha prosessi-in-JVM-setup selviytyi vain 89/120 pyynnöstä sekunnissa, ja verkkokustannus oli vain 2 ms 681 ms mediaanlatenssista.
- **Googlen OKF + Apache Ossie**: Open Knowledge Format tallentaa liiketoimintakontekstin ja käyttörajoitteet jäsenneltyinä Markdown-tiedostoina, jotta agentit tietävät milloin ja miten mittareita saa käyttää.
- **Michelinin ensimmäinen Kafka DR-harjoitus paljasti ajankohtaisuusongelman**: lokin, offsetien ja sovellustilan palautus ei välttämättä osu samaan loogiseen aikaan, ja tapahtumien toisto voi korruptoida terveitä järjestelmiä.
- **FOCUS 1.5 tuo AI-mallikohtaisen laskutuksen ja pyytäjä-attribuution**: avoin FinOps-standardi yhtenäistää pilvi-, SaaS- ja AI-kustannusdatan ja helpottaa laskujen täsmäytystä.
- **Ontology Anything**: avoin Rust-työkalu muuttaa dokumentit ja median tietämysgraafeiksi ja kytkee jokaisen faktan lähteeseensä; räätälöityjen skeemojen testeissä se ei kuitenkaan löytänyt kaikkia suhteita.

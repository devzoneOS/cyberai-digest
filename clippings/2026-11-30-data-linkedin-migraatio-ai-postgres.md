---
pvm: 2026-11-30
lahettaja: dan@tldrnewsletter.com (TLDR Data)
kategoria: ai_news
tunnisteet: [linkedin, database-pin, code-mode, tool-calling, postgres, pgaibench, lakehouse, microsoft-ignite, horizondb]
---

# TLDR Data 30.11.2026

- **LinkedInin Database Pin -migraatio:** Lyhytikäiset reititystietueet pitävät asiakkaan lukuja ja kirjoituksia samassa tietokannassa, kunnes replikointi ehtii, minkä ansiosta Oracle-to-MySQL-migraatio onnistui nollakatkolla ja ilman datamenetystä.
- **Code Mode vs. tool calling:** Benchmarkissa Code Mode kulutti ~120x vähemmän tokeneita ja oli 18x nopeampi 100 alkion tehtävissä; suorat työkalukutsut olivat luotettavampia yksinkertaisissa hauissa ja tehokkaampia alle ~16 työkalun kohdalla.
- **Voiko AI muokata tuotanto-Postgresta turvallisesti?** PostgresAI:n pgaibenchissä 13/408 AI-generoitua muutosta oli haitallinen; live-kloonilla harjoittelu ja riippumaton AI-katselmoija olisi estänyt 12 näistä 13 hyväksyen samalla 377/378 turvallista muutosta.
- **Converged DB vs. lakehouse agenteille:** Kirjoituskriittiset luvut kuuluvat transaktionaaliseen tietokantaan, analytiikka kestää replikointiviiveen; työt kannattaa jakaa konsistenssitarpeen mukaan.
- **Microsoft Ignite 2026:** Azure HorizonDB (PostgreSQL-yhteensopiva, natiivi vektori-indeksointi), zero-copy-federointi Salesforce Data 360:n ja Fabric OneLaken välillä sekä MCP-yhteensopiville agenteille avautuvat tietämysgraafit Foundry IQ:ssa.
- **Honeycomb Lambda Managed Instances -määrä:** Siirto pay-per-wallclock-mallista katkaisi kyselykustannuksia ~40 % (US) ja ~56 % (EU).
- **Uudet työkalut:** Mason (drop-in Postgres-luku-replika analytiikkaan: GROUP BY 15,7 s vs 0,193 s) ja Peat (Neonin serverless-Postgresin forkki PG18/PG19:lle).

Gmail-aihe: LinkedIn's Pinned Migration 📌, Code Mode vs. Tool Calling 📊, Testing AI Against Postgres 🐘

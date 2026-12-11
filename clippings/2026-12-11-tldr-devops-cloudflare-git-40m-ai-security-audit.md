---
kategoria: ai_security
tunnisteet: [devops, ci-cd, cloudflare, uber, github, asp-net-cve, security-audit, agentit]
lahde: TLDR DevOps
paivamaara: 2026-12-11
gmail_aihe: "40M Git Repos 📦, Failover Drills 🔥, AI Security Audits 🔍"
---

# TLDR DevOps 11.12.2026 – tiivistelmä

**Cloudflare Artifacts kasvoi yli 40 miljoonaan repositorioon kolmessa kuukaudessa.** Arkkitehtuuri perustuu repositorykohtaisiin Durable Object -objekteihin ja sulautettuun SQLiteen, ja se kattaa nopean repoluominnan, suorat tiedosto-API:t ja lyhytikäiset, repoalueiset tunnukset.

**Kriittinen ASP.NET RCE (CVE-2026-142748).** Microsoft julkaisi 8.12. korjaukset etäsuoritushaavoittuvuuteen ASP.NET-runtimen käännöspipelissä ("Nemesiis"); korjausten asentaminen on kiireellistä.

**Cloudflaren tekoälykäyttöinen tietoturvatarkistustyökalu päivittyi.** Työkalu jakaa repositoriot kohdennettuihin katselmointeihin, ristiintarkistaa havainnot lähdekoodiin ja tukee täysiä auditointeja, inkrementaaliskannauksia ja CI-muutostarkistuksia Claude Coden, Codexin ja OpenCoden kanssa.

**Uber validoivat failover-toimintaa tuotannossa Muttloader-järjestelmällä.** Ohjain ohjaa live-liikennettä vähemmillä palveluinstansseilla kohti kohde-CPU-kuormaa, ja terveyden valvonta keskeyttää turvattomat testit automaattisesti ilman koko yhtiön harjoitusta.

**Cloudflare avasi sivutason dataa tekoälyindeksointiin.** Noin 1 %:n pilotti auttoi OpenAI:ta indeksoimaan satoja miljoonia uusia sivuja; asetus on oletuksena päällä ja sivustot voivat kieltäytyä.

**GitHubin marraskuun käytettävyysraportti.** Viisi häiriötä ja eteneminen Azure-siirrossa: 46 tuotanto-MySQL-primääristä 51:stä toimii Azuressa, prioriteettipohjainen kuormanhallitus otettiin käyttöön ja tietokannan disaster recovery -harjoitus palautti palvelun 4 min 40 s:ssa ilman datamenetystä.

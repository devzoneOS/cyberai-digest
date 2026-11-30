---
kategoria: cyber_news
tunnisteet: [apache-http2, wfx-loot, artex-pentest, gsocket-c2, maersk]
---

# Apache HTTP/2 -haavoittuvuus, WFX-Loot ja ARTEX-agentit

- Apache HTTP Serverin mod_http2-muistivirhe (CVE-2026-119618, CVSS 9.8) antaa tunnistautumattomalle hyökkääjälle palvelinprosessin hallinnan versioissa 2.4.55-2.4.70, kun HTTP/2 on käytössä. Korjaus: päivitys 2.4.71:een tai jakelun paikattuun pakettiin (esim. RHEL 9), tai h2/h2c:n poisto kaikista Protocols-direktiiveistä (ainoa vaihtoehto arkistoiduille mod_h2-versioille).
- WFX-Loot-kampanja: varastetuilla GitHub-tunnuksilla avattiin 61 764 pull request -sondia 4 837 tililtä, ja vähintään 1 835 repositorio ajoi hyötykuoren ja menetti tunnukset. Haittaohjelma varastaa GitHub Actions -salaisuudet, pilviroolit, OIDC-tokenit, paikalliset tunnustiedostot ja tekoälypalvelujen tokenit; se voi väärentää pakolliset tilatarkistukset, muokata AWS:n trust-politiikkoja ja lisätä Azuren federated-identiteettejä, jotka säilyvät token-kierron yli.
- ARTEX-agenttien puolustusopas: tekoälyä käyttävät hyökkääjät muunsivat julkiset salasananpalautussivut ja paljastetut OpenAPI-määrittelyt pilvipääsyksi, joskus päivässä ilman yhdenkään haavoittuvuuden hyödyntämistä. Agentit validoivat yli 200 asiakassalaisuutta noin kolmessa minuutissa ja pitivät 25-31 sekunnin taukoja mallin odotusaikoina; Unit 42 laski 609 ARTEX- ja 1 323 CyberStrikeAI-isäntää. Suojaus: poista OpenAPI-määrittelyt ja source map -tiedostot julkisista sovelluksista, rajoita itsepalvelupohjaisten identiteettivirtojen tahtia, korvaa pitkäikäiset avaimet rooleilla sekä metsästä kanaria-käyttäjänimiä ja write-then-delete-testejä.
- Global Socket -C2: hyökkääjät käyttävät GSocket-avointa työkalua salaiseen komento-ohjaukseen curl-vaiheistetulla skriptillä /dev/shm:ssä kernel-thread-nimillä naamioituna pysyen cronin, systemd:n ja shell-profiilien kautta.
- Maersk joutui 5 miljoonan dollarin kiristyksen kohteeksi ja Baker Tilly ilmoitti asiakkailleen kolmannen osapuolen palveluntarjoajan tietomurrosta (nimet, SSN:t, osoitteet), mikä muistuttaa toimitusketju- ja kumppaniriippuvuuksien riskeistä.

## Liite: Gmail-aihe
Apache HTTP/2 flaw 🌐, Linux 59 AI kernel bugs 🐧, Maersk $5M extortion 💰

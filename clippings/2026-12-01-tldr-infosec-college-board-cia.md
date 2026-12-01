---
pvm: 2026-12-01
lahde: TLDR Newsletter
kategoria: cyber_news
tunnisteet: [data-breach, college-board, cia, runescape, rhysida, rsa, post-quantum, datadog]
gmail_aihe: "College Board breach 📝, CIA OSINT system breach 🕵️, 18-yr PXE firmware bugfix 🐛"
---

# College Board breach 📝, CIA OSINT system breach 🕵️, 18-yr PXE firmware bugfix 🐛

## Uutinen 1

College Board vahvisti tietomurron: hyökkääjät pääsivät ammattitilien rekisteröintisivun haavan kautta ja nollasivat opiskelijoiden salasanoja kiitospäivän aikana. Kolmannen osapuolen toimittaja, joka säilyttää esim. veroilmoituksia, murtui erikseen samaan aikaan.

## Uutinen 2

Jagex (RuneScape) paljasti luvatonta pääsyä järjestelmiinsä: altistuneita ovat tilisähköpostit, salatut salasanat ja MFA-tiedot. Maksutiedot eivät paljastuneet, ja pelaajia kehotetaan vaihtamaan salasanat ja MFA-tunnukset.

## Uutinen 3

Hyökkääjä murtautui CIA:n OSINT-analyysijärjestelmään ja varasti luokittelematonta tietoa. Hyökkäyksessä käytettiin raportin mukaan ARTEX-tekoälypenträysorkestraattoria; CIA:n mukaan luokiteltuun dataan tai verkkoihin ei kohdistunut vaikutusta.

## Uutinen 4

Rhysida-liittolaisen paljastunut staging-palvelin osoitti murtojen ajettavan tekoälykoodausagentilla (OpenCode): tunnuksia ilman MFA:ta vuotaneet VPN-kirjautumiset, oletussalasana ja Metabasen SQL-injektio (CVE-2026-72898) riittivät jalansijaksi. Puolustajille: MFA VPN:iin, Metabaseen patch ja muuttumaton varmuuskopiointi.

## Uutinen 5

RSA:n murtumisvarautumisopas: priorisoi kanavat, joissa RSA kuljettaa salaisuutta (static-RSA TLS 1.2, salattu sähköposti), siirry hybrid ML-KEM-avaintenvaihtoon ja Ed25519/ECDSA-allekirjoituksiin. NIST IR 8547 poistaa RSA:n käytöstä 2030 jälkeen, joten siirtoon kannattaa ryhtyä jo.

## Uutinen 6

Datadogin agentic-haavoittuvuusmetsästys rakentuu ihmisen tarkastamiin threat pack -Markdown-dokumentteihin, jotka kuvaavat järjestelmän turvallisuusinvariantit ja vähentävät LLM-työkalun vääriä positiiveja.

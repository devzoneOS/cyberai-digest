---
kategoria: cyber_news
tunnisteet: [hmrc, tietomurto, ivanti, keycloak, post-quantum, siem, uk]
pvm: 2026-12-22
lahde: TLDR Information Security (dan@tldrnewsletter.com)
gmail_aihe: "UK tax 8.5M data leak 🇬🇧, Ivanti Cloud ITSM down 🚨, Guitar Center card leak 🎸"
---

## Keskeiset uutiset

- **HMRC:n tietomurto piilossa 8,5 miljoonalta** – Britannian verovirasto tiesi jo maaliskuussa 2023 WebLogic-palvelimensa CVE-2017-10271-haavoittuvuudesta mutta piti riskiä hyväksyttävänä. Hyökkääjät varastivat puhelinpalvelun asiakasrekisteristä nimiä, osoitteita ja puheluaikoja ja olivat verkossa lokakuuhun 2023 asti. NCSC hälytti tammikuussa 2024, mutta virasto ei ole edelleenkään ilmoittanut 8,5 miljoonalle asiakkaalleen tietojen varastamisesta.
- **Ivanti sulkee pilvi-ITSM:nsä** – Ivanti keskeytti pilvi-ITSM-palvelunsa 20.12. hyökkääjien varastettua tallennettuja integraatiotunnuksia, joita on jo käytetty asiakkaiden Microsoft 365 -kirjautumisiin. Suositellaan integraatiosalaisuuksien kierrättämistä ja sovelluskirjautumien tarkistamista 17.12. alkaen; Ivanti on julkaissut 23 epäillyn IP-osoitteen listan.
- **Keycloak-kriittinen haavoittuvuus hyödynnetty** – Avoimen lähdekoodin identiteetintarjoajassa oli viime kuussa paljastunut kriittinen flaw, jolla voi ohittaa salasanan ja MFA:n, koska Keycloak ei seuraa, kuka käyttäjä todennettiin ulkoisen identiteetintarjoajan kautta. Incident response -tiimit tutkivat nyt murtoviestejä, joissa Keycloak on saattanut olla sisäänpääsyreitti.
- **Post-kvantum SSH-avaimet käytännössä** – Yhdistelmäavaintyyppi ssh-mldsa44-ed25519 vaatii sekä ML-DSA-44- että Ed25519-allekirjoituksen, mutta avaimet ja allekirjoitukset ovat kooltaan moninkertaisia perinteisiin nähden. Erityisesti FIDO-avaimet ja SSHFP-tuet puuttuvat vielä, joten vanhat avaimet kannattaa pitää rinnalla siirtymän ajan.
- **"Harvest now, decrypt later"** – Yhdysvaltojen ja Kiinan komissio katsoo Kiinan keräävän salattua dataa nyt luettavaksi vuosien päästä, ja AI saattaa lyhentää aikataulua. GAO havaitsi, ettei yksikään 24 liittovaltion virastosta ollut testannut post-kvantum-kryptografiaa. Pitkäikäisen arkaluonteisen datan järjestelmiin kannattaa siirtyä ensin.

---
kategoria: cyber_news
tunnisteet: [kubernetes, devops, post-kvantti, ssh, discord, aws, luotettavuus]
gmail_aihe: "Kubernetes 1.38 ☸️, Post-Quantum SSH 🔐, Discord Load Shedding 🚦"
lahteen_paivamaara: 2026-12-21
lahde: dan@tldrnewsletter.com (TLDR DevOps)
---

# Tiivistelmä: TLDR DevOps 21.12.2026

- **Kubernetes v1.38 sisältää 69 parannusta**, ml. vakaat pod-tason resurssit, in-place-pod-koonmuutokset ja DRA-osioidut laitteet. Uusina alpha-ominaisuuksina tulevat dynaamiset podit ja EvictionRequest-API, sekä kubectlin SPDY→WebSocket-siirtyminen on nyt täysin vakaa.
- **GitLab.com tukee post-kvantti-SSH-avaimia**: avaimen vaihto, palvelimen tunnistautuminen ja käyttäjäavaimet kestävät kvanttihyökkäyksiä OpenSSH 10.6:lla. GitLab 19.7 tuo hybrid-ssh-mldsa44-ed25519-avaimet kaikkiin versioihin.
- **Discordin kuormituksenpoistojärjestelmä** ylläpitää viestejä ja puheluita häiriötilanteissa: tier-rajapinnat katkaisevat matalan prioriteetin liikenteen ensin, ja järjestelmä käsittelee yli 400 miljardia vartioidutta RPC:ta päivässä estäen noin 4 miljoonaa pyyntöä automaattisesti.
- **AWS CloudFormation tukee pinojen aliaksia**, jotka mahdollistavat uudelleennimeämisen ilman resurssien luomista uudelleen. Molemmat nimet toimivat samanaikaisesti, joten skriptit voi siirtää vaiheittain.
- **Databricks päivitti tuhansia tietokantoja MySQL 8.4:ään** hyödyntäen elinkaaren hallintaa ja koodausagetteja, Blue/Green-päivityksiä kirjoitusvaltaisille tietokannoille ja testatun hätäpaluupolun.
- **AWS EKS Pod Identity tuo SPIFFE-identiteetit agenteille ja työmäärille (esikatselu)**: lyhytikäiset JWT:t ja X.509-sertifikaatit korvaavat tallennetut API-avaimet ja mahdollistavat mTLS:n työmääröiden välillä.

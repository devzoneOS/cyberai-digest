---
paivamaara: 2026-12-18
lahde: TLDR DevOps (dan@tldrnewsletter.com)
kategoria: vulnerabilities
tunnisteet: [devops, pilvi, tietoturva, github, cncf]
gmail_aihe: "Redis Breach 🔓, AWS WAF Update 🛡️, Cilium Fixes ☸️"
---

# TLDR DevOps 18.12.2026 - tiivistelmä

**Redisin murto varmistui.** Hyökkääjä käytti varastettuja GitHub-tokeneita pahantahtoisten workflowien ajamiseen ja nouti 8,4 Mt varmuuskopioita 26 basic-tason asiakastietokannasta. Redis mitätöi tokenit, sammutti GitHub Actions -työt ja vaihtoi pakettien allekirjoitusavaimen; paketteihin ei ole todettu manipulointia.

**AWS WAF laajensi IP-mainelistoja tekoälyvetoisia hyökkäyksiä vastaan.** Automaattisen hyökkäysinfrastruktuurin IP-osoitteet lisättiin hallittuun mainesääntöryhmään; päivitys tulee automaattisesti niille, jotka käyttävät sääntöä. Network Firewall täydentää suojauksen verkkokerroksessa.

**GitHub Enterprise näyttää julkisesti vuotaneet salaisuudet.** Adminit näkevät riskiarviossa, montako julkisesti vuotanutta secretiä on attribuoitu yritykselle, ilman Secret Protection-tilaustakin.

**Cilium 1.20.6.** Korjaa DNS-politiikan jumit, kun monta hostnamea ratkeaa samoihin IP-osoitteisiin, käynnistysaikaisen liikennehäiriön, vanhentuneet Hubble-kentät ja parantaa BGP-mainoksia moniverkkokorteilla.

**PgBouncer 1.26.2 korjaa 10 CVE:tä.** Merkittävin mahdollisti kirjautumisen vanhentuneilla tai ilman salasanaa olevilla rooleilla "md5"-arvolla, kun auth_query palautti NULLin.

**Muita:** New Relic Federated Logs yleistyi (data pysyy asiakkaan pilvitilillä ja -alueella); Kubernetes- ja etcd-projektit varoittavat, ettei sorona.xyz ole virallinen haavoittuvuuskanava; Copilot tuo dotfile-kustomoinnit pilviistuntoihin.

---
pvm: 2026-12-09
kategoria: vulnerabilities
tunnisteet: [linux, tcp-portit, kernel, shopify, rust, kubernetes, kueue, karpenter, formal-methods]
lahettaja: dan@tldrnewsletter.com
gmail_aihe: "Shopify’s Rust Rewrite 🦀, Linux Port Hijack 🔓, Smarter GPU Queues ☸️"
---

## 1. **Suojaamattomat käyttäjät voivat kaapata TCP-portteja Linux-ytimissä versiosta 4.11 alkaen**: haavoittuvuus mahdollistaa kuunneltavan portin haltuunoton, mikä voi johtaa liikenteen sieppaukseen ja palveluiden matkimiseen. Ylläpitäjien kannattaa arvioida altistus ja rajoittaa suojaamattomien käyttäjien oikeuksia.

## 2. **Shopifyn 90 päivän Rust-uudelleenkirjoitus**: Storefront Renderer korvattiin Rust-versiolla, ja lähes 20 000 pull requestia mergeattiin; AI-agentit varmistivat jokaisen muutoksen tallennettuja määritelmiä vasten. Lopputulos: kymmeniä miljardeja päivittäisiä pyyntöjä, CPU-käyttö ja mediaanivaste puolitettu.

## 3. **Kueue v0.21: kapasiteettitietoinen pääsy Karpenterin kanssa**: uusi alpha-ominaisuus CapacityBuffer koordinoi erätyöjen hyväksymistä Karpenterin kapasiteetin provisiointiin. Työt odottavat kapasiteettisignaalia ennen käynnistystä, ja aikakatkaisut vapauttavat kiintiöt, jos provisiointi jumittaa.

## 4. **Formaalit menetelmät ja property-pohjainen testaus korjasivat Teleportin samanaikaisuusbugin**: Russell Jones mallinsi P-kielellä tilanteen, jossa mittauksen arvo saattoi jäädä jumiin uudelleenkäynnistysten jälkeen, ja siirsi määritelmän property-pohjaisiksi Go-testeiksi regressioiden estämiseksi.

## 5. **AWS re:Invent 2026 painotti AI-agentteja**: keskeisiä julkistuksia olivat AWS Context, Greenlight-preview, avoin Ergo-malli ja P7-VeraRubin UltraServerit (72 NVIDIA Rubin GPU:a yhdessä NVLink-domainissa).

## 6. **Elastic + NVIDIA: agenttinen AI eristetyissä SOC-ympäristöissä**: Elastic ja NVIDIA julkaisivat referenssiarkkitehtuurin, jossa Nemotron 3 Ultra ajaa Elastic Securityn kanssa air-gapped-ympäristöissä, ja CD Foundation otti CI/CD Cybersecurity Guiden uudeksi avoimen lähdekoodin projektikseen.

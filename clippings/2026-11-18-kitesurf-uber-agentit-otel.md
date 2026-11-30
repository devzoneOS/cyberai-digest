---
kategoria: cyber_news
tunnisteet: [kubernetes, cloudflare-kitesurf, uber, openai-safety, observability]
---

# Kitesurf avoimeksi, Uberin agenttivaltuutus ja OpenTelemetry-suorituskyky

- Kubernetes poistaa kube-proxyn IPVS-backendin vuonna 2026, mikä lopettaa tuen tälle kuormantasausmoodille ja helpottaa SIG Network -tiimin ylläpitotyötä.
- Cloudflare julkaisi Kitesurf-selainmoottorin (suunniteltu AI-agenttien käyttöön) Apache 2.0-lisenssillä. Se parsii HTML:n, toteuttaa CSS:n ja JavaScriptin ja renderöi kuvakaappauksia Workersissa ilman selainkontaineria, ja tukee Chrome DevTools Protocolia esimerkiksi Puppeteer-asiakkaille.
- Uberin Secure AI -kehys hallitsee autonomisia agenteja koko niiden elinkaaren ajan: se arvioi, sopiiko agentin ehdottama toiminto käyttäjän pyyntöön, tarkoitukseen, käyttöoikeuksiin ja kontekstiin, yhdistäen rekisteröinnin, ajonaikaisen käyttäytymisvaltuutuksen ja jälkikäteisen toistoanalyysin. Per-agenttiaidot toimivat paremmin kuin geneeriset kynnykset.
- Salesforce säästi yli 5 M$ yhdistämällä vertikaalisen ja horisontaalisen autoskaalauksen EKS-laivastossaan: VPA säätää Istion CPU- ja muistirajoja, HPA skaalaa replicat proxy-yhteyksien mukaan, jolloin ohjaimet eivät reagoi samaan signaaliin.
- OpenTelemetry-keruuputki voi tulla pullonkaalaksi: opas käsittelee memory-limiterin sijoittelua, otannan kompromisseja ja sitä, miksi tail sampling tarvitsee trace-tietoisen reitityksen skaalatessaan horisontaalisesti.
- Claude-BugHunter sisältää 83 taitoa ja 681 raportointimallia 24 haavoittuvuusluokasta bugimetsästykseen ja red team -työhön Claude Coden taitojärjestelmässä.

## Liite: Gmail-aihe
Kitesurf 🪁, Social Tech Debt 🧑‍🤝‍🧑, OpenTelemetry Performance 🐎

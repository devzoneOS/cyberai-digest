---
kategoria: ai_news
tunnisteet: [kagent, cloudflare-spend-tpu-sync, kubernetes, flyio, gang-scheduling, tpu-sync]
---

# kagent 1.0, Cloudflare Spend Management ja TPU Sync

- kagent 1.0 (GA) on enterprise-valmis Agent Substrate -jakelu tekoälyagenttien ajamiseen Kubernetesissa. Se ratkaisee pod-per-agent-rajoituksen ajamalla agenttikuormat "aktoreina" lämpimissä työntekijäpooleissa: tyhjäkäynnillä olevat aktorit pysäytetään automaattisesti ja palautetaan uusien pyyntöjen saapuessa. Agent Substrate on nyt CNCF-projekti.
- Cloudflare Spend Management antaa pay-as-you-go-asiakkaiden asettaa kulukattoja ja keskeyttää toiminnan rajojen täyttyessä: beta kattaa Workersin ja Durable Objectsin ja tarjoaa lähes reaaliaikaisen kuluseurannan dashboardissa, CLI:ssä ja API:ssa.
- Fly.io heitti pois "puhelinluettelon": 6PN-yksityisverkossa jokaisella isäntälä ollut sadan tuhannen reititystietueen synkronoitu luettelo korvattiin laiskalla haulla, jossa isäntä pitää vain 100-200 tietuetta ja oppii reittejä tarpeen mukaan. Uusi muoto käyttää VXLANia ja standardiytimen komponentteja eBPF-logiikan sijaan.
- Kubernetesin sisäänrakennettu ajastin ei riitä hajautettuun tekoälykoulutukseen, jossa podit on asetettava oikean GPU-kaistanleveyden päälle samanaikaisesti; Kueue'n ja Coscheduling-lisäosien topologiatietoinen ajastus ja gang-ajastus ratkaisevat tämän.
- Google avasi TPU Syncin, C++-kirjaston KV-cachen ja painojen siirtämiseen TPU:iden välillä; TPU-infran avoin lähdekoodi on edelleen harvinaista.
- Työkaluja: Uptime Kuma (itse isännöity käytettävyysvalvonta, yli 90 ilmoituspalvelua) ja Airgorah (Wi-Fi-audityökalu, joka kaappaa liikennettä, ajaa deauthentication-hyökkäyksiä ja murtaa tukiasemien salasanoja; kirjoitettu Rustilla GTK4-käyttöliittymällä).

## Liite: Gmail-aihe
kagent 1.0 🆕, Cloudflare Spend Management 💰, TPU Sync ⚡️

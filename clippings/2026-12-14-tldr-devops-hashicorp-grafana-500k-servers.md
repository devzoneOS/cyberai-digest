---
kategoria: vulnerabilities
pvm: 2026-12-14
lahde: TLDR DevOps
gmail_aihe: "HashiCorp CI Breach 🔓, Grafana's AI 📊, 500K Servers ☸️"
tunnisteet: [hashicorp, IaC, grafana, observability, tekoäly-agentit, kubernetes, ohttp, cve]
---

# TLDR DevOps 14.12.2026

- **HashiCorpin CI-incidentin opetukset**: luvaton pääsy HCP Terraformiin johti palvelun keskeytykseen 9.12. Spacelift suosittelee lyhytikäisiä tunnuksia, itse omistettua tilaa, kiinnitettyjä riippuvuuksia ja ennen 5.12. julkaistujen hashien luottamista. IaC-putki on osa turvaperimetriä.
- **Grafana O11y-1 Flash**: avoin 27 miljardin parametrin malli rakentaa kojelaudat, kirjoittaa kyselyitä ja tutkii häiriöitä Grafanan MCP-palvelimen kautta; 81,3 % tehtävistä luotettavasti vs. paras Qwen 64,1 %.
- **Datadog Dogbase**: hallittu SQL-tietokanta reaaliaikaiselle analytiikalle, suunniteltu tekoälyagenttien rinnakkaisille kyselyille; yksityisesikatselussa.
- **Tekoäly tekee haavoittuvuuksien löytämisestä halpaa mutta korjaaminen on hidasta**: NVD:n Q3 2026 CVE-julkaisut kolminkertaistuivat vuodesta; kannattaa seurata altistusikkunaa ja rakentaa testattu pikakaista rollback-suunnitelmilla.
- **Konfiguraatiodrift on incident-luokka**: Lucid Motorsin GitOps-sovittelu pudotti drift-ticketit 24,3 -> 0,9 kuukaudessa 34 Kubernetes-klusterissa.
- **LinkedIn ajaa itse hallinnoimaa Kubernetesiä yli 500 000 bare-metal-palvelimella**: 20 huoltovyöhykettä per konesali rajoittaa virheellisen muutoksen vaikutuksen noin 5 %:iin, koko fleet korjataan alle 30 päivässä.
- **Meta käyttää Oblivious HTTPia erottamaan identiteetin pyynnöistä** WhatsAppissa ja Messengerissä; kolmannen osapuolen reley piilottaa IP-osoitteet.

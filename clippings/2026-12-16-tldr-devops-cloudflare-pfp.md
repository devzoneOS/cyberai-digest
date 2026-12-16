---
pvm: 2026-12-16
kategoria: cyber_news
lahettaja: dan@tldrnewsletter.com (TLDR DevOps)
tunnisteet: [cloudflare, ebpf, magic-transit, github-artifacts, microsoft-365-outage, zeroday, llm-router, kubernetes]
gmail_aihe: "Cloudflare Gets Programmable 🛡️, Microsoft’s Outage ⚠️, Cheaper AI Routing 🔀"
---

# TLDR DevOps 16.12.2026 – Ohjelmoitava reunasuodatus, M365-katkos ja nollapäivät

- **Cloudflaren Programmable Flow Protection (GA)**: Magic Transit -asiakkaat voivat ajaa omia C-ohjelmia, jotka suodattavat UDP-paketteja reunalla. Ohjelmat kääntyvät eBPF:ksi ja läpäisevät verifioinnin muistiturvallisuuden, terminoinnin ja pätevien päätösten osalta; avoin työkaluketju ja monitorointitila mahdollistavat testauksen ennen estoa.
- **Microsoft 365 -katkoksen opetukset**: Windows-muutoksen lock contention -vika kuormitti M365:n yhdyskäytäväpalvelimet, ja automaattinen liikenteensiirto vahvisti marraskuun katkosta. Yhdistettyjen vikatilanteiden testaus ja toipumisjärjestelmien kuormituksen rajoitus ovat korjauksia.
- **GitHub PR-artefaktit julkisessa esikatselussa**: pull requesteille tulee Artifacts-välilehti, johon voi kiinnittää Markdown- ja HTML-raportteja tietylle commitille: suorituskykyvertailuja, visuaalisia diffejä, arkkitehtuurikaavioita ja katselmointiyenvetoja REST-apin, CLI:n tai MCP-palvelimen kautta.
- **ZeroDay.Cloud 2026**: kilpailussa vahvistettiin 12 nollapäivää pilvi- ja tekoälyinfrastruktuurin peruspalveluista ja maksettiin yhteensä 810 000 dollarin palkkioita.
- **Weave Router säästää kustannuksia**: alla 50 millisekuntia mallin valitseva proxy leikkää API-kuluja 40–70 %:lla Anthropic-, OpenAI- ja Gemini-läppäriä vasten, ja sen voi ajaa itse omilla avaimilla.
- **Kinference ja Grad**: Buoyantin avoimen lähdekoodin Kubernetes-inferenssi-kontrollitaso vLLM:n päällä saavutti GA:n, ja Grad tarjoaa avoimen post-training-pinon 100 miljoonasta 27 miljardiin parametriin.

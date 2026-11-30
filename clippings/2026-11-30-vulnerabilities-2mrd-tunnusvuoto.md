---
pvm: 2026-11-30
lahettaja: dan@tldrnewsletter.com (TLDR DevOps)
kategoria: vulnerabilities
tunnisteet: [infostealer, tunnukset, tietovuoto, linkedin, database-pin, eks, owasp-api, ai-sre, envoy]
---

# TLDR DevOps 30.11.2026

- **2 miljardia tunnusta julkisessa tietokannassa:** Salpaamaton, julkisesti saatavilla oleva tietokanta paljasti noin 2 mrd. infostealer-haittaohjelmilta varastettua tunnusta (sähköpostit, salasanat, sessiotokenit, evästeet), 13 kertaa suurempi kuin vuoden aiempi 149M tapaus.
- **LinkedInin Database Pin:** Lyhytikäinen reititystietue pitää entiteetin liikenteen tietyssä tietokannassa kunnes replikointi ehtii, mikä mahdollisti nollakatkon Oracle-to-MySQL-migraation ilman datamenetyksiä.
- **EKS-alustan kaksi muuria:** Argo CD -projektirajoitukset + RBAC-synk-impersonointi eristävät tenantit yhdellä pull requestilla; vaaralliset Kubernetes-tyypit (esim. RoleBinding) estetään privilege escalationin ehkäisemiseksi.
- **OWASP API Security Top 10:** Kolme viidestä suurimmasta riskistä on autorisointivirheitä; suositukset palvelinpuolen tarkistukset, elävä API-inventaario ja liiketoimintalogiikan testaus.
- **AI SRE -agentit:** Ciroos AI SRE Teammate diagnosoi frameworkin rikkovan muutoksen alle 2 minuutissa (manuaalisesti ~30 min); Domino's automatisoi hälytystriagem MCP-palvelimella ja lykkäsi juurisyyanalyysin 30-45 minista ~10 minuuttiin.
- **AWS-päivitykset:** CloudFormation sai 206 uutta resurssityyppiä 88 palvelussa; Elastic Load Balancing for Envoy yleistyi; CloudWatch Omni integroituu PagerDutyyn.

Gmail-aihe: 2B Credentials Exposed 🔓, Zero-Downtime Migrations 🗄️, Managed Envoy ☁️

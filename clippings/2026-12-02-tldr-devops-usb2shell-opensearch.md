---
pvm: 2026-12-02
lahde: TLDR DevOps (dan@tldrnewsletter.com)
gmail_aihe: "USB to Root 🔓, Trillion-Scale Search 🔎, Linux in Your Browser 🐧"
kategoria: vulnerabilities
tunnisteet: [linux, cve, usb, opensearch, vektorihaku, observability, kontit]
---

# TLDR DevOps 2.12.2026 – tiivistelmä

- **USB2Shell (CVE-2026-98232)**: Linuxin SCSI-ytimessä oleva stack out-of-bounds -virhe antaa haitallisen USB-laitteen suorittaa komentoja root-oikeuksilla ilman käyttäjän toimia. Paikkaus on ajantasainen ylläpito kriittisille työasemille.
- **OpenSearch biljoona-asteikon vektorihaku**: Amazon OpenSearch Service voi nyt tallentaa ja hakea biljoona-asteikon vektoreita yhdestä domainista; p90-viive kuuman datan osalta alle 25 ms OpenSearch 3.9:llä. Kustannusoptimoitu storage laskee hintaa per vektori yli 40-kertaisesti.
- **Datadog L1-L7 Map**: Esikatselussa oleva kartta näyttää TCP-uudelleenlähetykset, virheet, viiveen ja läpäisyn, ja sen voi suodattaa saatavuusvyöhykkeen, VPC:n, security-ryhmän ja kuormitantajan mukaan.
- **Agentit tuotannon valvojina**: production-expectations-kyky lähettää hälytykset ensin agenteille evidensseineen automaattisia korjauksia varten; ihmiset mukaan vain päätöksenteossa. Menetelmä löysi kirjautumissähköpostivian, jonka tavalliset dashboardit missasivat.
- **Piilotettu datamenetys OpenTelemetryssä**: Collector voi hiljaisesti pudottaa telemetriaa, kun memory limiter kieltää uuden datan. New Relicin "Receiver refused" -metriikka paljastaa ongelman, jota vientivirheet eivät näytä.
- **Kontit ja selaimet**: Kiri on Rustilla kirjoitettu kevyt konttiruntime (kontin käynnistys n. 2,5 ms, noin 80x Docker Desktopia nopeampi). Unkernel puolestaan käynnistää Linux 7.x -ytimen WebAssemblyna sekunnissa aarch64-binaareille aidolla MMU:lla selaimessa.
- **Post-kvantti ja infra**: Cloudflaren analyysi vahvistaa, etteivät uudet kvanttialgoritmit uhkaa ML-KEM- ja ML-DSA-standardeja. AWS julkaisi avoimen Terraform-providerin agentic CX designerille (21 resurssityyppiä) ja 88 proaktiivista hallintosääntöä CloudFormation/CDK:lle.

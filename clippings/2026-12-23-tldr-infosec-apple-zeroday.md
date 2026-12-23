# TLDR Information Security 23.12.2026 – Applen zero-day ja Linux Dirty Wrap

- **Kategoria:** vulnerabilities
- **Tunnisteet:** apple, zero-day, dirty-wrap, linux-kernel, clickdimensions, articulo, rapid7, cloud-secrets
- **Gmail-aihe:** Apple zero-day patched 🍎, GPT-6.2 Cyber root RCE 🤖, Linux Dirty Wrap root 🐧

## Keskeiset uutiset

**Apple paikkasi aktiivisesti hyödynnetyn MobileBack-zero-dayn.** OpenAI:n ja Citizen Lab:n tutkijat löysivät korkean vakavuuden SQL-injektiohaavoittuvuuden Applen varmuuskopiointikehyksestä; sillä voi lukea ja muokata sovellusdataa, ohittaa suojaukset, nouka oikeuksia ja ajaa järjestelmäkomentoja. Apple varoitti "erittäin kehittyneestä hyökkäyksestä".

**Dirty Wrap (CVE-2026-145930, CVSS 7.8) antaa paikalliselle käyttäjälle root-oikeudet Linuxissa.** kTLS-sivucache-virha on ollut olemassa ytimen 4.20 lähtien ja mahdollistaa Docker-kontin pakojen Ubuntu 22.04/24.04:ssa; Debian ja AlmaLinux ovat paikanneet, Ubuntu ei. Hyökkäystiedostoja on nähty hosting-palvelimilla joulukuusta lähtien.

**ClickDimensions sammutti alustansa, kun hyökkääjät käyttivät sovellussalaisuuksia 18 vuokralaisessa.** Huntress havaitsi asiakassalaisuuksilla haettuja tokeneita Dataverseen, Azure Resource Manageriin ja Microsoft Graphiin. Asiakkaiden tulee poistaa Entra ID -client secret ja tarkistaa MFA.

**ARTEX-operaattori automatisoi tunnusten varastamisen tuotantolinjaksi.** Hyökkääjä latasi kohteet 500:n erissä tekoälypohjaiseen hyökkäysalustaan ja keräsi mm. 174 n8n-tunnusta ja 310 salauskandidaattia. Puolustajien kannattaa välttää julkisia hallintakäyttöliittymiä ja siirtyä lyhytikäisiin tunnuksiin.

**Tekoälyagentit tekevät jo rekognosointia, hyväksikäyttöä ja liikkumista verkossa.** Sekoian mukaan Storm-0940 saavutti pilvipääsyoikeudet usein kolmessa tunnissa ARTEX-kehyksellä; ihmiset valitsivat kohteet useimmissa 2026-murroissa, mutta täysin autonomiset hyökkäykset odotetaan vuodelle 2027.

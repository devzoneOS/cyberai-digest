---
kategoria: vulnerabilities
tunnisteet: [cisco, cve-2026-131524, cisa, linux, dirty-wrap, ktls, trend-micro, toimitusketju, github-actions, gemini-titanium]
gmail-aihe: "Cisco ASA CVSS 10 RCE 🚨, Linux Dirty Wrap root 🐧, Google Gemini Titanium 🛡️"
lahettaja: dan@tldrnewsletter.com
pvm: 2026-12-17
---

# TLDR Information Security 2026-12-17

## Cisco ASA/FTD CVSS 10 -haavoittuvuutta hyödynnetään aktiivisesti
CVE-2026-131524 on VPN-verkkopalvelimen CVSS 10.0-vika Cisco ASA- ja FTD-palomuureissa. Kirjautumaton hyökkääjä voi lähettää muokattuja HTTP-pyyntöjä ja suorittaa koodia root-oikeuksilla laitteissa, joissa SSL VPN tai IKEv2 on päällä. Kiertotapaa ei ole, ja CISA asettanut paikkausmääräajan 19.12.

## Linux Dirty Wrap antaa etuoikeudettomille käyttäjille root-oikeudet
Uusi Linux-ytimen kTLS-moduulin haavoittuvuus mahdollistaa paikallisen etuoikeuksien nostamisen. Käytännössä hyökkääjä voi pakottaa ytimen ylikirjoittamaan tiedoston sivuvälimuistin: konsepti todistettiin ylikirjoittamalla /bin/su-binäärin välimuistikopio, jolloin kirjautumisesta saa root-oikeudet.

## Trend Micro vahvistaa tietomurron NemesIIS-hyökkäyksen kautta
Trend Micro myöntää tietomurron, joka toteutui Microsoft IIS -palvelimessa NemesIIS-haavoittuvuutta hyväntekemällä. Kumppaniportaalin asiakastiedot, mukaan lukien nimet, sähköpostiosoitteet, käyttäjänimet ja portaalien salasanat, ovat paljastuneet.

## Bex-toimitusketjuhyökkäys vuoti pilvi- ja Kubernetes-tunnukset julkisiin GitHub Actions -lokeihin
Ylläpitäjän todennäköisesti kaapatun GitHub-tilin kautta bex-co/bex-repoon tuli seitsemän allekirjoittamatonta commitia, joiden CI-koukut keräsivät tokeneita, SSH-avaimia ja Kubernetes-salaisuuksia. Muokattu lokin suodatin päästi Base64-rivit (EXFILB64::-etuliite) julkisiin Actions-lokeihin, ja tunnukset haettiin tuntikohtaisilla ajastetuilla workflowilla.

## Agentic-toimitusketjuhyökkäys osui satoihin organisaatioihin
Hyökkääjät kaappasivat DEUTZ:n SerDia-diagnostiikkatyökalun päivityskanavan ja työnsivät tunnuksia varastavia skriptejä yli tuhanteen laitteeseen joulukuun alusta. Skriptit keräsivät selainkirjautumisia, SSH-avaimia, AWS- ja Git-tunnuksia sekä VPN-asetuksia, ja nimeämiskaaviot viittaavat agentic-kehykseen, mahdollisesti ARTEX-johdannaiseen.

## Google Gemini Titanium kyberpuolustukseen
Google julkaisi Gemini Titaniumin varmenttiavuille kumppaneille Fairwind Beacon-ohjelman kautta. Chomen testauksessa malli löysi 140 tuntematonta haavoittuvuutta, Wiz:n pentest-agentti pääsi kirjautumattomaan pilvipääsyyn 15 minuutissa, ja malli saavutti 92,2 % SEC-bench Pro -tuloksen.

## Rapid7 yhdistää Metasploitin ja NVIDIA garakin
Uusi Metasploit-lisäosa yhdistää msfconsolen NVIDIA garakiin, jolloin testaajat voivat ajaa yli 190 koetta AI-järjestelmiä vastaan ja tallentaa tulokset muitten Metasploit-loydösten rinnalle.

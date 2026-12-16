---
pvm: 2026-12-16
kategoria: vulnerabilities
lahettaja: dan@tldrnewsletter.com (TLDR Information Security)
tunnisteet: [nemesiis, iis, cve-2026-142748, mato, ransomware, hdcp, ledger, arista-ngfw, tietoturva]
gmail_aihe: "IIS NemesIIS RCE worm 🐛 , HDCP 2.x keys leaked 📺 , Ledger RNG leaks keys 🔐"
---

# TLDR Information Security 16.12.2026 – NemesIIS-mato, HDCP-avaimet ja Ledgerin RNG-virhe

- **NemesIIS-mato**: Itsestään leviävä NemesIIS Autohunt -mato hyödyntää CVE-2026-142748-haavoittuvuutta (CVSS 9.8), joka sallii tunnistautumattoman etäsuorituksen IIS- ja ASP.NET-palvelimilla. Huntress löysi 3 395 tartunnan saanutta palvelinta, ja patchin julkaisun jälkeen 48 tunnissa nähtiin kahdeksan hyödyntöoperaatiota mm. Cobalt Striken ja lunnasohjelmien kera.
- **HDCP 2.x -avainten vuoto**: Tutkijan tekoälyagentti löysi julkisista näyttöjen firmware-kuvista vastaanottimen yksityisiä avaimia: 814 kuvasta ja 31 brändin 303 mallista vuoti 12 vastaanottiidentiteettiä. Globaali vakio LC128 palautettiin OnePlus 7 Pro:n TEE-sovelluksesta, ja FPGA-vastaanotin purkaa suojattua HDMI-videota.
- **Ledgerin RNG-virhe**: Ledgerin käyttöjärjestelmän cx_bn_rng()-funktio täytti 64 tavun puskurista vain 40 ja jakoi tuloksen parillisella luvulla, jolloin jokaisen arvon kuusi alinta bittiä olivat 000001. Tätä suoraan Schnorr-nonceena käyttäneet sovellukset vuotivat osan yksityisavaimesta jokaisessa allekirjoituksessa; Bitcoin Taproot -tilit ja usean muun lohkoketjun tilit ovat vaarassa, ja rahoja on siirrettävä uudelle siemenelle.
- **Arista NGFW -ketju**: Bishop Fox ketjutti viisi Arista NGFW 17.5.0 -haavoittuvuutta niin, että matalaoikeuksinen käyttäjä saa root-oikeudet (CVE-2026-136812, -136815, -136813). Valmistaja korjasi kaiken versiossa 17.5.1 marraskuussa.
- **TerminalFix-hyökkäys**: Väärennetty Cloudflare-tarkistus houkutteli uhrin liittämään komennon Windows Terminaliin, mikä kiersi tavallisen ClickFix-ilmaisun. Noin kaksi tuntia myöhemmin operaattori oli varastanut SAM-/SYSTEM-/SECURITY-hivet ja valmistellut lunnaskohtausta; hive-varas on syytä käsitellä koko paikallisen tunnistetietovaraston palautuksena.
- **Tietovuodot lyhyesti**: Barnes & Noble ilmoitti tietovuodosta Yotpo-alustan kautta (nimet, sähköpostit, puhelinnumerot), MetLife paljasti marraskuun hyökkäyksen vieneen USA:n etuusportaalista hyöty-, henkilö- ja maksutietoja, ja Gumtreessa varastettiin muun muassa salasanatiivisteita.

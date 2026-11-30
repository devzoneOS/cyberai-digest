---
pvm: 2026-11-30
lahettaja: dan@tldrnewsletter.com (TLDR Information Security)
kategoria: cyber_news
tunnisteet: [sap, github, tietovuoto, hugging-face, gguf-malware, webrtc, skimmer, cve, sql-injection, cloud-one]
---

# TLDR Information Security 30.11.2026

- **SAPin GitHub-murto:** Hyökkääjät varastivat työntekijöiden autentikointitokenit SAPin GitHub-kehitysympäristöstä ja pääsivät kopiointimaan ja muokkaamaan lähdekoodia. SAP rajoitti GitHub-pääsyt, pysäytti build-putket ja kiersi koodin allekirjoitusavaimet; asiakkaita kehotetaan tarkistamaan päivitysten allekirjoitukset.
- **Malware GGUF-malleissa (Hugging Face):** Mir2k-niminen toimija piilotti Windows RAT:n kahteen "uncensored"-GGUF-malliin; skannaus löysi 5 haitallista mallia ja 2 428 latausta. Uhrien selaintunnukset ja lompakot varastettiin ja Moneroa miinattiin Torin kautta.
- **Yhdysvaltain ilmavoimien Cloud One murto:** Hyökkääjät tunkeutuivat pilvialustaan alkuvuonna 2026. Tehtäväkriittiset ja luokitellut järjestelmät eivät kärsineet, ja Pentagonin Cyber Defense Command torjui uhan.
- **V8 kumosi konstanttiaikaisen JS-kirjaston:** constant-time-js vuoti salaisuusriippuvaista välimuistikäyttäytymistä V8:n ToBoolean-käsittelyn takia. Ylläpitäjä julkaisi korjatun version 0.5.0 ja pyysi CVE:tä.
- **WebRTC-korttiskimmer:** Hyökkääjät istuttivat skimmerin Samsoniten, Revoven ym. verkkokauppojen kassasivuille muokatun Quorum-pikselin kautta; varastettu data lähti WebRTC-datakanavan kautta, jota CSP connect-src ei estä.
- **DIGIT-alustan kriittinen SQL-injektio:** Intian kahden miljardin ihmisen e-government-alustassa CVE-2026-136706 (CVSS 9.3) salli tunnistautumattoman etähyökkääjän ajaa mielivaltaisia SQL-kyselyitä. Korjaus versiossa v2.9.3.
- **New Balance Japan 3,7M asiakasta:** Kolmannen osapuolen (KARTE-alusta) murto paljasti 3,7M asiakastietuetta, mm. 120K hashattua sähköpostiosoitetta.
- **Uusia työkaluja:** sqlguardllm (LLM:n ja tietokannan välinen SQL-firewall) ja 1time.io (salaisuuksien selainsalause AES-256-GCM, avain URL-fragmentissa).

Gmail-aihe: SAP GitHub breach hit 🚨, New Balance 3.7M leak 👟, WebRTC checkout skimmer 💳

---
kategoria: cyber_news
tunnisteet: [tietomurto, haavoittuvuus, litellm, gemini, nestle, omega, apt
gmail_aihe: "Gemini chat title leak 🤖, LiteLLM CVSS 9.9 flaw 🚨, OMEGA customer breach ⌚"
lahteen_paivamaara: 2026-12-21
lahde: dan@tldrnewsletter.com (TLDR Information Security)
---

# Tiivistelmä: TLDR Information Security 21.12.2026

- **Kiristysryhmä The Cabal julkaisi Nestlén Microsoft Entra ID -hakemiston**: lähes miljoona työntekijä- ja vierastiliä sekä yli miljoona sähköpostiosoitetta paljastui. Mukana myös kuluttaja- ja kumppanitietoja.
- **LiteLLM-proxyssä viisi haavoittuvuutta (korkein CVSS 9.9)**, jotka mahdollistavat admin-tunnuksen kaappauksen ja tekoälypalveluiden API-avainten varastamisen.
- **Googlen Geminin Punctual-kellopalvelu vuoti chat-otsikoita**: ilman tunnusta, evästeitä tai OAuth-tokenia pystyi striimaamaan muiden käyttäjien keskustelujen otsikoita, koska käyttäjä-ID-suodatin puuttui. Ilmoitettu 7.9., korjattu 19.11.
- **OMEGA-kellovalmistaja ilmoitti tietomurrosta**, joka paljasti asiakkaiden nimet, sähköpostit, puhelinnumerot ja ostosten summat. Murrettiin kolmannen osapuolen maksuyhteensopimiskomponentin kautta.
- **ReversingLabs analysoi 24 657 DLL:ää NemesIIS-hyökkäyksistä (CVE-2026-142748)**: 76 % pyynnöistä eteni koordinaattorin suorittamiseen, pilvisalaisuuksien varastamiseen ja kiristyshaittaohjelmien asentamiseen. Oletusarvoiset IIS-lokit jättävät varastetun datan näkymättömään.
- **Microsoftin ClickClickFix-kampanja hyödyntää tekoälyagenteja**: haitallinen prompt.md ohjasi agentin kopioimaan Chrome- ja Edge-evästetietokannat ja lähettämään ne ulos. Mukana kuusi Defender KQL-metsästyskyselyä.

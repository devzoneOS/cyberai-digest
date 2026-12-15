---
kategoria: ai_security
tunnisteet: [openai, skydive, prompt-injection, gitlab, cloudflare, safari, meta, devtools]
lahettaja: dan@tldrnewsletter.com
gmail_aihe: "ChatGPT Skydive 🖥, AI anxiety 😰, using React Native in 2026 📱"
paivamaara: 2026-12-15
---

# TLDR Dev 15.12.2026

- **Skydiven tekninen tarkastelu**: Skydive striimaa työpöydän videon suoraan mallille, joka näkee muutokset napsaillessaan ja kirjoittaessaan. OpenAI:n OSWorld 2.1 -testeissä tehtäväaika pieneni 11 minuutista noin 2 minuuttiin samalla tarkkuudella.
- **GitLabin piilotettu prompt-injection**: GitLab 19.2+ upottaa issue-sivuille käyttäjille näkymättömän, admin-toiminnolta suojaamattoman lohkon, joka ohjeistaa tekoälyagentteja lukemaan tiettyjä tiedostoja ja pitämään GitLabin CLI:tä pakollisena työkaluna. Lohko löytyi, kun koodausagentti huomautti piilo-ohjeista.
- **Cloudflare lopettaa 1.1.1.1:n Belgiassa**: Brysselin tuomioistuimen määräyksen jälkeen Cloudflare vetää 1.1.1.1-julkisen DNS-resolverinsa maasta 2.1., mikä voi katkaista käyttäjien pääsyn sivustoihin selityksettä. Yhtiön mukaan yksityisyyttä suojaavien resolverien poistaminen ei torju merkkejä väliaikaista tuomista merkittävästi.
- **Safari 27.3**: 87 uutta ominaisuutta ja 435 bugikorjausta, mm. JavaScriptin Temporal API ja @function-määrittelyt CSS:ssä.
- **Metan Astryx**: Avoin React 19- ja StyleX-pohjainen design-järjestelmä (beta) yli 200 komponentilla ja MCP-rajapinnalla koodausagenteille; kasvatettu sisäisesti 8 vuotta ja voimaa yli 13 000 sovellusta.
- **Go-projektin LLM-aikakausi**: Go-tiimin muutoslistaukset kaksinkertaistuivat kolmessa kuukaudessa, mutta satunnaisten kontribuutioiden hyväksymisaste puolittui 30 prosenttiin. Tekoälyllä tuotettu koodi pitää ymmärtää itse ennen arviointia.
- **HTTP-välimuistitesti**: Kahdeksasta cache-header-asetuksesta vain hajautetut tiedostonimet + max-age=31536000, immutable ja no-cache HTML:ssä olivat sekä nopeita että ajan tasalla julkaisun jälkeen.

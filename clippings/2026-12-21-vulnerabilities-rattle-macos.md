---
kategoria: vulnerabilities
tunnisteet: [rattle, formaalinen-varmennus, macos, typescript, ci, kääntäjät]
gmail_aihe: "Big AI vs open models 🔓, bugs in a verified parser 🐛, coding blind at 910 WPM 🎧"
lahteen_paivamaara: 2026-12-21
lahde: dan@tldrnewsletter.com (TLDR Dev)
---

# Tiivistelmä: TLDR Dev 21.12.2026

- **Kolme bugia Anthropicin muodollisesti varmennetussa Rattle-parserissa**: parseri todistettavasti noudattaa kielioppimääritystä, mutta määritelmä itse käsittelee väärin esimerkiksi vihjeen merkkiliteraalin edessä. Varmennus todistaa toteutuksen määritelmän mukaiseksi, ei sitä, että määritelmä on oikea.
- **17 vuotta macOSissa piillyt virhe**: install -C kopioi tiedoston liput lähdepäätteestä kunhan sisältö on sama, ja tyhjentää läpinäkyvästi pakattujen tiedostojen compressed-lipun. Aiheutti tyhjän /etc/ssl/cert.pem-tiedoston ja git-virheitä CI-koneissa.
- **TypeScript 7.1 tuo Content Mappers -lisäosat**, jotka antavat kääntäjän tyypittää muita kuin JS-tiedostoja kuten SQL, TOML ja Vue suoraan ilman .d.ts-tiedostoja tai taustaprosesseja.
- **Testi: paras kieli Claude Code -agentille**: Ruby, Python ja JavaScript olivat nopeimpia, halvimpia ja vakaimpia; staattisesti tyypitetyt kielet olivat noin 1,4-2,6-kertaisia kalliimpia. Tulos pätee pieniin nollasta aloitettuihin projekteihin.
- **Anthropicin ja Microsoftin väitetään ajavan TRACE-lakia**, joka vaatisi henkilöllisyystarkistuksen mallien lataamiseen tai jakeluun Yhdysvaltain alustoilla (mm. Hugging Face ja GitHub). Se kohdistuisi avoimiin malleihin ja vaikeuttaisi startupien toimintaa.
- **GitLab.com tukee nyt post-kvantti-SSH-avaimia (ML-DSA, OpenSSH 10.6+)**, suojaten Git-liikenteen tulevia kvanttihyökkäyksiä vastaan.

---
kategoria: cyber_news
tunnisteet: [httpx-rce, maileva-tietomurto, noisytcp, defender-lpe, agentic-offensive]
---

# Agenttipohjaiset hyökkäyskehykset ja Apple Secure Exclaves

- Elasticin analyysi viidestä agenttipohjaisesta hyökkäyskehyksestä (ARTEX, CyberStrikeAI, Cairn, PentAGI, HexStrike) osoittaa, että ne antavat LLM:n ohjata skannereita, shellejä ja pilvi-CLI:itä 2-25 sekunnin purskeissa ilman valtuutustarkistuksia kooditasolla. ARTEX ja CyberStrikeAI vaihtavat proxya ja User-Agentia eston yhteydessä; GTIG ja Mandiant ovat havainneet neljä kehystä oikeissa murtoyrityksissä, ja Microsoft on yhdistänyt ARTEXin Storm-0940-ryhmään. Puolustajien kannattaa päättää etukäteen, mitkä havainnot käynnistävät automaattisen eristämisen, ja yhdistää IP-estot token- ja istuntomitätöintiin.
- Ruby httpx 1.9.0:ssa CVE-2026-129784 (CVSS 8.5): kun multi_json puuttui, JSON-rungot jäsennettiin Oj-kirjaston oletusobjektitilassa, jolloin haitallinen palvelin saattoi muuntaa vastauksensa mielivaltaisiksi Ruby-objekteiksi; JFrog ketjutti ActiveSupport-luokat Rails-sovelluksessa koodin suoritukseen sovelluskäyttäjänä ilman käyttäjän toimia (korjattu versiossa 1.9.1).
- La Posten tytäryhtiö Maileva joutui tietomurron kohteeksi, jossa paljastui 22 miljoonan ihmisen nimet ja postiosoitteet.
- NoisyTCP: 11 vuotta vanha NULL-osoitinviittausvirhe Linux-ytimen TCP-pinossa voi kaataa Nginx-, Apache- ja SSH-palvelimet oletusasetuksilla. Tunnistautumaton hyökkääjä voi muokatulla paketilla laukaista kilpailutilanteen ja aiheuttaa palvelunestohyökkäyksen.
- Microsoft Defender for macOS -LPE (CVE-2026-50657 & -50658): IPC-asiakkaan tarkistus nojasi PID-hakuun ja senhetkiseen suoritettavaan polkuun, joten oikeudeton prosessi saattoi yhdistää ja uudelleenkäynnistää Microsoftin allekirjoittamaan binääriin; hardlinkiin nojaava diagnostiikkakomento luki minkä tahansa tiedoston juurina, ja autorisaatioblobin unohtanut karanteenipyyntö ohitti tarkistuksen kokonaan, minkä avulla voitiin kirjoittaa cron-merkintä ja saada root-komentorivi. Microsoft korjasi molemmat.
- Apple Secure Exclaves: Applen piirillä eristetyt ajoympäristöt käsittelevät mikrofoni- ja kameratietoja pääkäyttöjärjestelmästä erillään; datasta tuotetaan vain rajattua metadataa (esim. tunnistettu henkilö, herätysana), raakadata hävitetään käsittelyn jälkeen, ja indikaattorit varmistetaan ennen anturidatan rajoilta poistumista (HomeView ja iPhone 18 Pron "Hey Siri").

## Liite: Gmail-aihe
Agentic Offensive Frameworks 😈, Apple Secure Enclaves 🍎, California AG Sues OpenAI 👨‍⚖️

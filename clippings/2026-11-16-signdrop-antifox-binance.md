---
kategoria: cyber_news
tunnisteet: [signdrop-0day, antifox-pentest, tsmc-tietovuoto, binance-heist, clfs]
---

# Windows SignDrop 0-day, AntiFox-pentest ja Binance-murto

- Nightmare Eclipse julkaisi SignDropin, Windowsin zero-dayn, jolla tavallinen käyttäjä saa System-oikeudet. Hyökkäys ketjuttaa Common Log File Systemin, Windows Defenderin, symboliset linkit ja tiedosto-oikeudet: Defender avaa käyttäjän luoman CLFS-säiliön, minkä jälkeen CLFS luo puuttuvan autentikointitiedoston Defenderin System-oikeuksilla. Tekniikka ohittaa tutkijan mukaan antiviruksen tampersuojan ja toimii Windows 11 26H2:ssa ja Windows Server 2025 Experimentalissa, kun CLFS-autentikointi on 0 tai 1.
- AntiFox-niminen avoimen lähdekoodin pentestialusta on Arctic Wolfin mukaan liitetty hyökkäyksiin, joissa ASPX-web-shellit asennettiin varastettujen IIS-sovellusten kautta ja hyökkääjä luki konfiguraatiot, tietokantatunnukset ja AWS-tunnukset, joilla se listasi AWS-palveluita aina tuotannon Secrets Manager -arvoihin ja S3-objekteihin asti. AWS:n omat palvelut eivät ole vaarantuneet; suosituksena vähimmäisoikeudet (least privilege), IMDSv2, pitkäaikaisten avainten poisto konfiguraatioista ja GuardDuty.
- TSMC vahvisti työntekijöiden henkilötietojen vuodon: hyökkääjä huutokauppaa 6,9 Gt dataa (henkilötunnukset, osoitteet, yhteystiedot, pankkitiedot). TSMC:n mukaan varkaus tapahtui pilvipalveluntarjoajan järjestelmistä, ei omista.
- Binance-murron ensimmäinen analyysi: 29.10. hyökkääjä lähetti "Binance 14" -kuumaan lompakkoon transaktion, joka sisälsi 50 EIP-7702-valtuutusta; lompakon noncea vastaava astui voimaan, minkä jälkeen lompakko ajoi hyökkääjän sweeper-sopimusta omana koodinaan 3 t 49 min ajan ja tyhjennettiin seitsemän kertaa automaattisten täydennysten jatkuessa. Nostokiellot eivät ulottuneet ketjutoimintaan, joten kassahallintatiimien tulee seurata lompakoissa ilmestyvää koodia ja pitää EIP-7702-peruutusmenettely valmiina.
- 1Password for Agents antaa agentin kirjautua ilman salasanan näkemistä: käyttäjä hyväksyy, laajennus täyttää tunnukset vain vastaavalla sivulla ja pyyhkii ne epäonnistumisen sattuessa.

## Liite: Gmail-aihe
Disgruntled Researchers Drop Windows 0-Day 🪟, Google's New Disclosure Policy 🤐, Cyber Chaos Monkey 🐒

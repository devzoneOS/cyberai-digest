# Vite-, WP Rocket- ja TeamCity-haavoittuvuudet sekä Jamf-vuoto

**Kategoria:** vulnerabilities
**Tunnisteet:** vite, wp-rocket, teamcity, cve, rce, jamf, honeypot, dkim, screenconnect, lifestance
**Gmail-aihe:** Leaked Jamf 41K Macs hit 🍎, GPT 6.2 Breaches UK Cyber Range 🇬🇧 , LifeStance 2.1M leak 🧠

## Uutiset

- **Vite CVE-2026-140097 (CVSS 9.1):** yksi autentikoimaton pyyntö verkkoon näkyvään Vite-dev-palvelimeen riittää koodin suorittamiseen Node-prosessissa ja projektin ulkopuolisten tiedostojen lukemiseen. VulnCheckin_honeypotit näkivät hyödyntöyrityksiä ja DugganUS kirjasi 44 skanneriyritystä 19.11. jälkeen. Päivitä versioihin 6.4.6, 7.3.8, 8.1.7, 8.2.5 tai 8.3.7 ja sido dev-palvelin localhostiin.
- **WP Rocket CVE-2026-125812 (CVSS 9.8):** versioissa ennen 3.24.2 hyödyntäminen mahdollistaa autentikoimattoman PHP-koodin suorituksen, kun LazyLoad tai Host Fonts Locally on käytössä. Hyödyntäminen alkoi 25.11. ja on jo automatisoitunut; korosta wp-media-*.php-tiedostojen tarkistusta.
- **TeamCity On-Premises CVE-2026-136858:** autentikoimaton hyökkääjä voi esiintyä build-agenttina, kaapata buildit, varastaa salaisuudet ja istuttaa peukalointeja artefakteihin. Kaikki on-prem-versiot ovat haavoittuvia; päivitä 2026.1.7:ään, 2026.2.3:een tai 2026.3:een.
- **Jamf-vuoto:** GitGuardian löysi 893 Jamf Pro -tunnistetietoa julkisista GitHub-commiteista ja Docker Hub -kuvista, joista 35 toimi yhä ja antoi hallinnan yli 41 000 Maciin.
- **Feikki-Adobe-päivityskampanja** lataa aidon, allekirjoitetun ScreenConnect-asennuksen piilotetun framen kautta; Check Point linkitti sivut tietojenkalastelukittiin, joka kätkeytyy skannereilta. Allekirjoituksen validius ei todista asennuksen hyväksyttävyyttä.
- **DKIM-uusinta ja sähköpostien replay-hyökkäykset:**DKIM allekirjoittaa viestin osia, mutta runko voi lähettää muuttumattomana uudelleen; poista vanhojen avainten DNS-tietueet kierrättaessä.
- **Salaisuuksien hallinta koodausagenteille:** AWS-tunnistetiedot ~/.aws-kansiosta periytyvät agenteille; Docker-hiekkalaatikkojen ja jatkuvasti uudelleentunnistautuvan brokerin yhdistelmä pitää avaimet hallinnassa.

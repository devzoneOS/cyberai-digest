---
pvm: 2026-12-02
lahde: TLDR Information Security (dan@tldrnewsletter.com)
gmail_aihe: "pCloud Pass breach hit ☁️, Boston Scientific leak 🏥, PQ crypto still safe 🛡️"
kategoria: cyber_news
tunnisteet: [tietomurto, haavoittuvuus, oauth2, tls, llmjacking, post-kvanttikryptografia, docker]
---

# TLDR Information Security 2.12.2026 – tiivistelmä

- **pCloud Pass -murre**: 27.11. kyberhyökkäys pCloud Pass -salasanamanagerissa paljasti käyttäjien sähköpostiosoitteet ja johti kirjautumisyrityksiin. Hyökkääjät saivat myös täysin salatut holvikopiot, jotka eivät ole luettavissa ilman master-salasanaa. Suurin riski on tietojenkalastelu, joka anelee master-salasanaa ja 2FA-koodeja.
- **Erlang/OTP TLS -haavoittuvuus (CVE-2026-124286, CVSS 9.1)**: Keskeyttäjä voi ohittaa TLS 1.2 -autentikoinnin allekirjoittamattomalla ServerKeyExchange-viestillä, jolloin asiakas hyväksyy todentamattoman palvelinyhteyden. Koskee Erlang/OTP 17.0:aa ja uudempia. Korjaus: päivitä tai käytä vain TLS 1.3:aa.
- **TrojanPony**: Huijaus levisi troijalaisilla tekoälykoodausagenttien lisäosilla ja taidoissa 487 julkiseen GitHub-repositorioon. Windows-järjestelmissä se latkaisee Defenderin poikkeuksia, kiertää UAC:n ja manipuloi AMSI:tä; varastetut GitHub-tokenit voivat paljastaa CI/CD-salaisuudet.
- **RabbitMQ OAuth2-virhe (GHSA-cfvg-5q96-8mhm, CVSS 9.1)**: Todentamaton kutsuja saa management-portin kautta allekirjoitetun tokenin halutuilla oikeuksilla ja voi luoda pysyvän ylläpitotilin sekä lukea jonot kaikista virtuaali-isännistä. Korjattu 4.4.1:ssä ja 4.3.8:ssa; 4.2-haaralla ei ole korjausta.
- **LLMJackaus**: Mandiantin ja Googlen GTIG havaitsevat lisääntyneesti hyökkääjiä, jotka käyttävät varastettuja pilvitilejä LLM-avainten kaappaamiseen ja myyntiin. Mukana on metsästysvinkkejä AWS:lle, Azuren ja GCP:lle.
- **Post-kvanttikryptografia on edelleen turvallista**: Cloudflaren arvion mukaan Anthropicin uudet hilatomialgoritmit (Module-LWE, Module-SIS) ovat puhtaasti teoreettisia ja vaatisivat miljardeja loogisia kvantteja. RSA ja elliptiset käyrät murtautuisivat todennäköisesti ensin, ja Cloudflare suojaa jo 73 % verkkoliikenteestään post-kvanttisalaavalla.
- **Docker-kerrokset paljastavat avaimet**: Truffle Security löysi lokakuussa 8 349 toimivaa salaista avainta Docker Hub -kuvista. Tiedostot, jotka "poistetaan" myöhemmässä kerroksessa, pysyvät luettavissa aiemmissa kerroksissa; eräässä AMD-kuvassa oli elävä Databricks-token ja Hugging Face -tokeneja.
- **Boston Scientific ja valtionhyökkäyksiä**: Vishing-hyökkäys paljasti yli 177 000 ihmisen tiedot pilvisovelluksista. UK kutsui eläkeviraston hyökkäystä "tekoälyvahvistetuksi" ja Kanada varoittaa julkisten sivustojen mahdollisesta sulkemisesta AI-hyökkäyksen jälkeen.

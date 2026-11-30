---
kategoria: cyber_news
tunnisteet: [apache-rce, kagent-ga, codemender, heroku-migrator, lyft-payments]
---

# Apache HTTP/2 -RCE:n puolustusnäkökulma ja Heroku-migraatio

- Apache HTTP Serverin HTTP/2-moduulin kriittinen RCE-haavoittuvuus juontuu assign_headers()-funktion kilpailutilanteesta; Wizin mukaan 64 % pilviympäristöistä sisältää haavoittuvia resursseja. Korjaus: päivitys 2.4.71:een tai uudempaan, tai HTTP/2-tuen poistaminen käytöstä.
- Solo.io julkaisi Agent Substraten ja kagentin enterprise-versiot yleiseen saatavuuteen: tyhjäkäyntiagentit pysäytetään ja palautetaan kysynnän mukaan, Agentgateway pakottaa identiteetin ja politiikan liikenteeseen; OutSystems ja Swissquote ajavat pinoa tuotannossa.
- Google Cloudin arkkitehtuurikuvaus liittää CodeMender-turvallisuusagentin Git-pull requesteihin Cloud Runissa: slash-komennot varmistavat ja korjaavat löydökset, ja lyhytikuiset OIDC-tokenit poistavat tallennettujen avainten tarpeen.
- PlanetScales avoin Heroku Migrator siirtää tietokantoja useiden teratavujen kokoluokkaan ilman loogista replikointia Bucardon triggeripohjaisella replikoinnilla; prosessi jaetaan datasiirto- ja indeksinrakennusvaiheisiin, mikä nopeuttaa kopiointia noin viisinkertaisesti.
- Lyftin Fake Payment Provider mallintaa monimutkaisia häiriöskenaarioita (osittaiset valtuutukset, viivästyneet veloitukset, palautukset), joita testikorteilla ei voi: skenaariologiikka sulautetaan suoraan maksutokeniin, jolloin simuloidut käyttäjät voivat testata uudelleenyritys- ja varmistuspolkuja turvallisesti stagingissa ja tuotannossa.

## Liite: Gmail-aihe
Apache Server Vulnerability 🥷🏻, Heroku Migration 🦅, CodeMender 🔨

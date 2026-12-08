---
kategoria: vulnerabilities
pvm: 2026-12-08
lahde: TLDR Information Security (dan@tldrnewsletter.com)
tunnisteet: [lenovo, hid-hyökkäys, exchange, zero-day, infostealer, hashicorp, google-rce, teamviewer]
gmail_aihe: "Lenovo dock HID attack 💻, Exchange zero-day 🚨, Hidden Infostealers 🥷"
---

# TLDR Information Security 2026-12-08

- **Lenovo ThinkPad -telakkaan piiloutuu HID-hyökkäysväylä.** InfoGuard havaitsi, että telakka kuljettaa allekirjoittamatonta, salaamatonta firmwareta, ja sen Infineon USB-sarjasillissa on todentamaton valmistustila, jolla hyökkääjä voi muuttaa telakan väärennetyksi HID-näppäimistöksi, joka kirjoittaa uhrien koneille ilman firmware-uudelleenkirjoitusta. Korjausta ei ollut julkaisuhetkellä.
- **Microsoft Exchange -zero-day CVE-2026-145693 on aktiivisessa hyötykäytössä ilman patchia.** CVSS 9.3 -XSS-haavoittuvuus paikallisen Exchangen OWA:ssa antaa muokatun sähköpostin ajaa JavaScriptiä uhrin selaimessa ja lukea tai lähettää postia. Exchange 2016 ja 2019 eivät saa korjausta.
- **Mixpanel tutkii murtovälikättä**: hyökkääjä käytti kolmannen osapuolen avoimen lähdekoodin median lataus-haavoittuvuutta ja pääsi osaan asiakkaista. Mixpanel patchasi, kirjasi kaikki ulos ja käänsi tunnukset.
- **HashiCorpin julkaisuavaimia varastettiin**: 5.12. kaksi bot-tiliä työnsi haitallisia haaroja 12 repo­on (Vault, Terraform-providerit ym.), ja GitHub Actions -putket varastivat CI/CD-salauksia ja pilvitunnuksia. Haitallista koodia ei ehtinyt oletushaaroihin tai julkaisuihin.
- **Google.comin RCE tuotti 75 000 dollarin palkkion**: tutkija löysi palvelinpohjaisen template-injektion Google Formboxista, luki Datastore-tunnuksen roskakeruusta ja sai etäsuorituskäyttöön pilvipalvelutilin 58 oikeudella.
- **TeamViewer kehottaa patchaamaan maksimivakavuuden RCE-ketjun** (Remote, Tensor, ONE). Hyötykäytöstä ei ole näyttöä, mutta päivittämättömien kannattaa poistaa ohjelmisto käytöstä.
- **Piilotetut infostealer-laajennukset YouTubessa**: Check Point seurasi 1 075 videota, jotka ohjasivat Roblox-pelaajat vale-"monitili"- ja shader-laajennuksiin; ne varastivat evästeitä mm. OpenAI- ja Anthropic-alustoilta. Chromium Enterprise -politiikalla kannattaa estää pakkaamattomien laajennusten asennus.
- **LG Energy Solution pysäytti tuotannon kaikissa 15 akkutehtaassa** verkkohyökkäyksen jälkeen. Noin 2,5 tunnissa eristetyt verkot ja tuotannon uudelleenkäynnistys ovat eteneneet paikkakohtaisesti.

---
paivamaara: 2026-12-18
lahde: TLDR Information Security (dan@tldrnewsletter.com)
kategoria: cyber_news
tunnisteet: [tietoturva, kyberturvallisuus, tietovuodot, haavoittuvuudet, post-kvantti]
gmail_aihe: "DOJ alert system breach 🚨, Abbott 14.5M data leak 🏥, 1Password Incident root cause 🔐"
---

# TLDR InfoSec 18.12.2026 - tiivistelmä

**Yhdysvaltain oikeusministeriön hätäilmoitusjärjestelmä murrettu.** Hyökkääjät kopioivat 10.12. tiedostoja ministeriön hätäilmoitusjärjestelmästä, joukossa työntekijöiden puhelinnumeroita ja tekstiviestejä. Hyökkäysaalto hyväksikäyttää NemesIIS-haavoittuvuutta (CVE-2026-142748), korjaamattoman IIS/ASP.NET-koodin suoritushaavan, joka paikattiin 8.12. Microsoft suosittelee patchausta, uudelleenkäynnistystä ja varastettujen machine key -avainten vaihtoa.

**Redis-murto GitHubin kautta.** Hyökkääjä pääsi 13.12. käsiksi Redisin testitulospalveluun ja varastetuilla avaimilla työnsi pahantahtoisia workfloweja yhdeksään repositorioon sekä vei 8,4 Mt varmuuskopioita 26 tietokannasta. Redis mitätöi tokenit, kierrätti allekirjoitusavaimet, eikä pakettien manipulointia ole todettu.

**BADFRIEND: Candirun zero-click-ketju Androidin WeChatiin.** Citizen Lab rekonstruoi alttiiksi jääneestä exploit-paneelista loogisten bugien ketjun, joka antoi täydet WeChat-oikeudet pelkällä kaveripyynnöllä ja sovelluksen avaamisella. Käyttäjiä tulisi päivittää WeChat 8.0.80+; mukanaan SQLCipherin vievät kehittäjät versioon 4.15.0 (CVE-2026-51936).

**1Passwordin marraskuun tietomurron syy.** Väärä "live coding" -haastattelu huijasi kehittäjän, jolta varastettiin GitHub-token; sillä ladattiin 1Passwordin lähdekoodi ja julkaistiin haitallinen release tuotantoon 24 minuutiksi. Palvelu ehti hakea USA:n asiakastietueita (nimet, sähköpostit, SRP-verifikaattorit), mutta ei holvin sisältöä.

**KOSA-agentit löysivät 44 CVE:tä CSIRT-työkaluista.** CERT Puolan katselmointi tuotti haavoittuvuuksia mm. Request Trackeriin, MISPiin ja nginxään; suositellut versiot RT 5.0.11/6.0.4, MISP 2.5.52, nginx 1.30.7/1.31.9.

**Muita:** Abbottin tietovuoto koskee 14,5 miljoonaa ihmistä; maailman johtajien passitietoja paljastui Etiopian, Nigerian ja muiden maiden rajajärjestelmien puutteista (mm. 800 000 nigerialaista passia); Zcash otti käyttöön post-kvantti-osoitteet (NU8); Go 1.26/1.27 tukee ML-DSA-allekirjoituksia.

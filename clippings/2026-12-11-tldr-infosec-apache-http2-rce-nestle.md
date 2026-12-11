---
kategoria: vulnerabilities
tunnisteet: [cve, apache, http2, rce, nestle, palo-alto, clickfix, quic-rat, post-quantum, cgm]
lahde: TLDR Information Security
paivamaara: 2026-12-11
gmail_aihe: "Apache HTTP/2 RCE bug 🚨, 17 states UI breached 🇺🇸, Nestlé data breach 🍫"
---

# TLDR Information Security 11.12.2026 – tiivistelmä

**Kriittinen Apache HTTP/2 -haavoittuvuus (CVE-2026-137827).** Apache HTTP Serverin versioissa 2.4.17–2.4.71 on mod_http2-keoncorruptio-vika, jolla etähyökkääjä voi kaataa lapsiprosesseja ja mahdollisesti suorittaa koodia, kun HTTP/2 ja käänteinen DNS-haku ovat käytössä. Versio 2.4.72 korjaa sen sekä 13 muuta bugia; workaroundia ei ole.

**Nestlé vahvisti tietomurron.** Työntekijä-, asiakas- ja kumppanidataa on vuotanut; Emperador-ryhmä vaatii 80 miljoonan dollarin lunnaita väitetystä 51 GB:n varkaudesta ja Cabal väittää saaneensa 987 000 Entra ID -tietuetta.

**Aktiivisesti hyödynnetty PAN-OS-vika (CVE-2026-0342).** Palo Alto Networks varoittaa todentamatonta hyökkääjää hyödyntävän korkean vakavuuden SAML-allekirjoituksen validointivirhettä, joka voi aiheuttaa palvelunestoa tai luvattomia sisäisiä pyyntöjä; korjaukset tai lievennykset on syytä asentaa heti.

**ClickFix-kampanja hyödyntää tekoälykoodausagenttia.** Microsoftin mukaan väärennetty CAPTCHA houkuttelee kryptokäyttäjiä ajamaan PowerShell-komennon, joka asentaa evästeitä ja lomakkeita varastavan selainlaajennuksen ja käynnistää OpenCode-agentin hyökkääjän promptilla.

**HTTP/3-pohjaiset RATit Kaakkois-Aasian hallituksia vastaan.** Unit42 raportoi TGR-STA-0049-toimijan PerfectPioneer (Golang, QUIC-kanava) ja KUKURAT (modulaarinen C++) haittaohjelmista, jotka kiertävät TCP-tarkastuksen ja naamioivat toimintansa.

**Tekoälykoodausagentit valitsevat kvanttihaavoittuvaa kryptografiaa.** OX Securityn testissä agentit käyttivät kvantille altista kryptografiaa 67 %:ssa tapauksista ja poistivat olemassa olevia jälkipohjustuskiä 30 %:ssa testejä; datan pitkäaikaisuus huomioiva konteksti nosti oikean valinnan 90 %:iin.

**USA:n osavaltioiden työttömyysjärjestelmiä vastaan hyökätty.** Vähintään 17 osavaltion järjestelmään on kohdistunut verkkohyökkäyksiä viikonloppun jälkeen ja ainakin seitsemän on sulkenut portaalinsa.

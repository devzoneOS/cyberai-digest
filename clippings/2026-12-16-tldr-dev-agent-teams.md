---
pvm: 2026-12-16
kategoria: ai_news
lahettaja: dan@tldrnewsletter.com (TLDR Dev)
tunnisteet: [anthropic, agent-tiimit, webgpu, go, rust, koodausagentit, llm-koulutus]
gmail_aihe: "Agent teams at Anthropic 📦, WebGPU’s new atomics 🎨, a bird in the primes 🐦"
---

# TLDR Dev 16.12.2026 – Agenttitiimit, WebGPU ja koodausagenttien läpimurto

- **Agenttitiimien skaalautuminen Anthropicilla**: suuremmat agenttiryhmät saavuttivat tavoitepisteet nopeammin kuin pienempiä, mutta pienet tiimit tavoittivat saman tason annettuaan enemman aikaa. Keskeinen kysymys on, missä tiimin kasvattaminen ei enaa kannata.
- **Koodausagentit valtavirtaistuvat**: JetBrainsin kyselyssa 90 % ammattilaiskehittajista ilmoitti kayttavansa koodausagenttia tyossa viikoittain. Pari GSM SDK:ta lisasi 75 megatavua Golbinariin, koska linkei voinut strippata kayttamattomia metodeja; suorat HTTP-kutsut nopeuttivat buildeja.
- **WebGPU 157–160**: reitittimessa syvyysarvon ja kolmio-ID:n pakkaaminen kahteen 32-bittiseen arvoon paivittyy yhdella atomarioperaatiolla tuetuilla laitteilla, miko tekeeclosest-hit-seurannasta tehokkaampaa.
- **Go ja LLM-aikakausi**: Go-projekti vaatii nyt kontribuoijia arvioimaan omat patchinsa ja selittamaan jokaisen muutetun rivin myos silloin, kun koodin kirjoitti tekoaly. Vailttavat tarkistukset voidaan sulkea ilman katselmointia.
- **Koodausagenttien hinta**: jaetut kayttorajat tekevat pienille tiimeille vaikeaksi ennustaa, mihin kuukausitilaus riittaa; aamun koodaus Codexilla voi vahentaa kehittajan kapasiteettia pahempaan paatelmiseen iltapivalla.
- **LLM-pohjainen pakkaus**: Voyage AI raportoi ilogs-pakkaimen olevan 26 kertaa paq8px8 nopempi tasolla 8 ja saavuttavan 1,4 kertaa paremman pakkaussuhteen agenttilokeissa ja Wikipedian tekstiss.

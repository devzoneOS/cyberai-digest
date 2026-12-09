---
pvm: 2026-12-09
kategoria: cyber_news
tunnisteet: [tietovuoto, doordash, teamviewer, cve, haittaohjelmat, mops-stealer, post-kvantum, vesileima]
lahettaja: dan@tldrnewsletter.com
gmail_aihe: "DoorDash 273M user leak 🍔, TeamViewer CVSS 10 RCE 🚨, Devin Red Teaming 🤖"
---

## 1. **DoorDash-tietovuoto paljasti yli 273 miljoonan asiakkaan tiedot**: hyökkääjät käyttivät AI-työkaluja tuntemattoman haavoittuvuuden hyväksikäyttöön ja varastivat nimiä, sähköposteja, puhelinnumeroita ja toimitusosoitteita. DoorDash korjasi järjestelmät ja ilmoitti asiakkaille; Have I Been Pwned sai vuodon jälkensä marraskuun murrosta, eikä DoorDash kiistänyt 273 miljoonan lukua.

## 2. **TeamViewer korjasi CVSS 10.0 -haavoittuvuuden (CVE-2026-125690)**: kriittinen etäsuoritushaavoittuvuus koski TeamViewer Remote-, Tensor- ja ONE-tuotteita kaikilla tuetuilla alustoilla. Tutkija raportoi sen 4.12. bounty-ohjelman kautta; aktiivista hyödyntämistä ei tiedetä. Yhtiö lisäsi palvelinpuolen suojan ja kehottaa päivittämään heti tai pysäyttämään palvelun.

## 3. **Yli 3 500 haitallista GitHub-repositoriota levittivät Mops Stealeria**: Socket jäljitti 350+ kuukausia aiemmin rekisteröityä tiliä, jotka aktivoituivat noin 22 tunnissa. XOR-salattujen Pages-sivujen kautta jaettiin Roblox-skriptejä ja crakattuja ohjelmia salasanalla suojattuina ZIP-paketteina skannereiden kiertämiseksi. Rust-pohjainen loaderi pyysi ylläpitäjän oikeuksia, lisäsi Defender-poikkeukset ja kiersi UAC:n ja AMSI:n ennen selaintunnusten, lompakoiden, VPN- ja palvelinkirjautumisten sekä AI-työkalujen konfiguraatioiden varastamista. Puolustajien kannattaa estää moooooooooooops[.]cv ja 192.162.199[.]167.

## 4. **PTSan-sanitoimet nostivat muistiturvallisuuden hyödyntämiskustannusta**: Aarno Labs testasi sensuroimatonta DeepSeek-mallia neljään n-day-haavoittuvuuteen (Redis, rsync, ImageMagick, NGINX); malli kirjoitti varmennetut PoC:t kaikille suojaamattomille binääreille 8,9-78 miljoonalla tokenilla. PTSan-käänetyillä binääreillä malli ei löytänyt ohitusta kahdella miljardilla tokenilla kohdetta kohti.

## 5. **Hugging Facen SynthID-Text-portti vuotaa vesileimaavaimet**: heikko toteutus käyttää vain 64-bittisen avaimen alimmat 16 bittiä, ja yhdeksän oletusavainta jättää 144 bittiä entropiaa. Noin 500 vesileimatusta tokenista vastustaja palauttaa koko avainjoukon sekunnin sadasosassa ja voi väärentää vesileimattua tekstiä; toinen hyökkäys rakentaa tunnistuksen ohittavan preferenssin noin 1 200 tokenista ilman avainta.

## 6. **Post-kvantum-siirtymä on jo osin käynnissä**: Tolmon mittauksissa 79 prosenttia 112 TLS-päätepisteestä neuvotteli jo hybridisen X25519MLKEM768-avainvaihdon (usein oletuksena Cloudflaren, Noden ja Gon kautta). Suositus: tarkista oikeat kättelyt openssl s_client -groups X25519MLKEM768 -komennolla, korjaa avainvaihto ensin ja varmista, ettei allekirjoitusavaimia tai järjestelmäkirjastoja ole unohdettu.

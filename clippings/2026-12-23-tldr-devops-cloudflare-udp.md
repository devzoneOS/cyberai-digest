# TLDR DevOps 23.12.2026 – Cloudflaren UDP-suoja ja post-kvanttisiirtyminen

- **Kategoria:** cyber_news
- **Tunnisteet:** cloudflare, udp-flood, ebpf, meta, post-quantum-cryptography, aws-codebuild, git, spotify-incident, nvidia
- **Gmail-aihe:** Cloudflare Fights Floods 🛡️, Smarter Caches 💾, MicroVM Builds ⚡

## Keskeiset uutiset

**Cloudflare rakensi eBPF-pistosuodattimet suojaamaan Realtime-palveluitaan UDP-tulvimilta.** Socket-kerroksen suodatus sopi infrastruktuuriin paremmin kuin XDP; jaetut rate limitit aiheuttivat aiemmin hyvinkin videoliikenteen pudotuksia.

**Meta kiihdyttää siirtymistään post-kvanttisalaukseen vuoden 2027 loppuun mennessä.** WhatsApp käyttää jo hybridistä post-kvanttisuojausta palvelinyhteyksissä ja alkaa ottaa sitä käyttöön päästä päähän salatuissa yksi-yhteen-viesteissä mobiilissa ja verkossa.

**AWS CodeBuild tuo Lambda MicroVM -buildit.** Jokainen build saa eristetyn MicroVM:n Docker-tuella ja kahdeksan tunnin aikarajalla; konfiguraatioissa on tarjolla 16 vCPU:ta ja 32 Gt muistia, ja buildispécit toimivat muuttumattomina.

**Git 2.98.0 julkaistiin.** Kokeellinen laajennus antaa repositorioiden ilmoittaa objektitallennus-backendinsä, ja git log --follow -suorituskykyregressio korjattiin; Git 3.0 on suunniteltu keväälle 2027.

**Spotifyn 29.9.2026-katkos johtui kahden julkaisumuutoksen yhteisvaikutuksesta.** Argo Rollouts -siirtymä ja Argo CD:n Deployments-kattava ignore-sääntö pitivät kirjautumispalvelun minimikokona, ja palautumisliikenne oli noin 200-kertaista normaalista.

**NVIDIA julkaisi NOCA-työkalupakin tekoälyagenttien turvallisen tietokoneenkäytön tutkimukseen.** Se ajaa tehtäviä eristetyillä kohdekoneilla, tukee erillisiä suunnittelu- ja suoritusmalleja ja tallentaa hyväksynnät ja toimet tarkastusta varten.

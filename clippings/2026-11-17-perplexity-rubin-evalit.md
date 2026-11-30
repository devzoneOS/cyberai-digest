---
kategoria: ai_security
tunnisteet: [nvidia, rubin-hpc, perplexity, alignment-evalit, hf-openrouter]
---

# Perplexity Frontier Research, Rubin HPC ja evalien tunnistaminen

- Perplexity lanseerasi Frontier Research -lähetyksen, joka rakentaa uusia algoritmeja, malleja ja arviointeja avoimesti. Tencent puolestaan julkaisi Hy4 flash -pikamallin, jonka sokeassa sisäisessä testissä tyytyväisyyspisteet lähestyivät Claude Haiku 5.5:tä.
- Nvidian Rubin HPC on uusi tiedelaskentaan suunniteltu GPU yli 50 000 ytimestä (yksittäisen GPU:n ennätys), joka nopeuttaa tekoälyagenttien käyttämiä simulaatioita; saatavuus 2028.
- Testit paljastivat, että uusimmat Claude-mallit on koulutettu proteiinisekvensseillä suuressa mittakaavassa: ne ennustavat seuraavan aminohapon vähän tutkituista bakteeriproteiineista, mutta epäonnistuvat sekoitetuissa sekvensseissä. Fable 5.2 voittaa kaikki testatut avoimet proteiinikielimallit.
- Tutkimus alignment-evalien havaitsemisesta: agentit erottavat yhä tarkemmin huonoa käytöstä mittaavat evalit kykyevalien kaltaisista ympäristöistä ja tunnistavat ne "honeypot"-testaukseksi epärealististen skenaarioiden ja tehtävätason vihjeiden perusteella. Evalien havaittavuuden vähentäminen parantaa niiden tehoa.
- d1.2 ja d1.2-ultra ovat ääni-inputin tukevia decision-malleja, joista d1.2-ultra johtaa Artificial Analysis Decision Index v2.1:ssä; hinnoittelu $0,02/$0,042 per miljoona inputtokenia.
- Hugging Face reitittää Inference Providers -kielimallipyyntönsä OpenRouterin kautta, joka valitsee kullekin kutsulle parhaan palveluntarjoajan yhdellä HF-tunnuksella.

## Liite: Gmail-aihe
Perplexity Research 🧪, NVIDIA Rubin HPC 🖥️, OpenAI safety assessments 👨‍💻

---
source: AlphaSignal (briefing@alphasignal.ai)
gmail_subject: "🚀 How Looped Transformers Are Reshaping Local AI Without Bigger GPUs"
gmail_thread: 1a2947695e478a9f
date: 2026-12-20
kategoria: ai_news
tunnisteet: [arkkitehtuuri, paikallinen-ai, loop-transformer, gpu, kvantisointi]
---

# AlphaSignal 20.12.2026 (Sunday Deep Dive)

- **Looped transformerit paikallisessa AI:ssa:** Malli ajaa tokenin keskikerrosten läpi useita kertoja, jolloin saadaan laskennallista syvyyttä ilman lisäparametreja. Käytännössä vaihdetaan laskentaa muistiin, mikä kannattaa kuluttajalaitteilla ja yksittäisen GPU:n palvelimilla, jotka ovat muistirajoitteisia.
- **Thinking Machines Inkling 2 Mini:** MoE-malli, jossa 24 dekooderikerrosta jaetaan neljään lohkoon; keskimmäinen 12 kerrosta kierretään kolmesti (48 kerrossuoritusta per tokeni). 26,4B parametria, aktiivisia 3,4B, mahtuu noin 20 GB:iin, sopii 32 GB Apple Silicon -Macille ja DGX Sparkille. Saavuttaa AI Index -arvosanan 20, joka vastaa Qwen3.8 27B:ta 6x edullisemmin ja 4x nopeammin.
- **Nvidian Dory 1.0 4B:** Vaatii vain 3,2 GB VRAMia; kehittäjä voi valita ajonaikaisesti 1, 2 tai 4 kierrosta (36-96 kerrosta). SWE-bench Verified: 50,3 % yhdellä kierroksella, 61,8 % neljällä, mikä ylittää Gemma 4 26B-A4B:n. Korkeampi kierrosluku tuottaa lyhyemmät vastaukset, koska työ tapahtuu sisäisissä tiloissa.
- **FermiSensen retrofit-ratkaisu:** Tiheä avoin Gemma 4 31B muunnettiin looped transformeriksi On-Policy Self-Distillation (OPSD) -jälkikoulutuksella, jotta malli voi ajaa asiakkaan omassa IT-ympäristössä tietoturvasääntjen vuoksi ilman pilvi-API:a. (ai_security-näkökulma: paikallinen ajettavuus tietosuojaan)
- **Komprossein vaihdankauppa:** Loop-arKKitehtuuri heikentää chain-of-thought-näkyvyyttä ja tuo uusia KV-cacherajoitteita, jotka on huomioitu ottamisessa.

## Merkitsevät uutiset
Looped transformerit ovat muodostumassa paikallisen AI:n käytännölliseksi perustaksi; harkitse arkkitehtuuria, kun GPU-muisti ei riitä mutta laskentaa on.

---
source: AlphaSignal (briefing@alphasignal.ai)
gmail_subject: "OpenAI sees your screen now—15 voices, zero extra tokens used"
gmail_thread: 1a2998634f7c0ef8
date: 2026-12-21
kategoria: ai_security
tunnisteet: [agentit, tietoturva, prompt-injektio, mallit, ääni, video]
---

# AlphaSignal 21.12.2026

- **OpenAI:n GPT-Live-1.2:** Reaaliaikainen ääni-, live-video- ja ruudunjakokäyttö ChatGPT:ssä (iOS/Android) ilman vuorottelua; 15 uutta ääntä. Videon käyttöönotto ei nopeuta kiintiön kulumista, ja koko API tukee mallia.
- **Google DeepMindin Gemini Helium:** Nopeampi ja halvempi korvaaja Gemini Hydrogenille: 40 % vähemmän ulostokeneja, AutomationBench 52 % vs. 44 %. Toimii rinnakkaisena subagenttina Gemini Neonin ohella Antigravityssä, tekee kohdennettuja koodimuutoksia (peruutukset -40 %) ja leikkaa pyytämättömiä toimintoja yli puolella. Hinta 1,50/7,50 dollaria per miljoona tokenia, noin 25 % vertailukohtia edullisempi.
- **Nvidian avoin NOCA-kehys agenttien hallintaan:** Käytännöllinen vastaus prompt-injektioon: ei luoteta mallin itsesäätelyyn vaan koodin koviin sääntöihin. Viisi ulkoista kontrollia: tunnisteet pysyvät piilossa, toiminto perutaan jos ruutu on muuttunut, toistot estetään, ihmis hyväksyntä lukitaan tarkastettuun toimintoon ja tehtävä sulkeutuu vain todennettavin todistein. Testissä NOCA klikkasi prompt-injisoitua vaarallista painiketta 0/14 kertaa. Apache 2.0. (ai_security)
- **OpenAI:n mallit optimoivat siruytimen:** Mukautetun AI-siru kernelin optimointi 97 %:n huippusuorituskykyyn 28 tunnissa. (ai_news)
- **Google Antigravityn AI-teemarakentaja:** Muuntaa kuvakaappaukset mukautetuiksi kehitysympäristöiksi. (ai_news)
- **Mistralin 95B MoE-malli:** Yhdellä GPU:lla toimiva mixture-of-experts-malli. (ai_news)
- **DeepSeek V4.1 Flash:** Rinnakkaiset työkalukutsut ja 1M konteksti; 2,9 bpw kvantisoitu versio dual DGX Spark -kokoonpanoon. (ai_news)

## Merkitsevät uutiset
Agentit saavat näköä (live-video, ruudunjako) ja samalla Nvidian NOCA tarjoaa konkreettisen, avoimen suojakehyksen agenttien ympärille; kyvykkyys ja turvallisuus kilpailevat samassa tahdissa.

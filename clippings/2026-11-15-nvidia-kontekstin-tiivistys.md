---
kategoria: ai_news
tunnisteet: [kontekstin-tiivistys, kv-cache, nvidia-tutkimus, token-talous, agentic-benchmarks]
---

# Nvidia: kontekstin lyhentäminen ei syö tarkkuutta

- Nvidian tutkimus haastaa oletuksen, että agentit tarvitsevat koko historiaansa: pitkiä konteksteja voidaan lyhentää merkittävästi tarkkuutta menettämättä.
- Kontekstin hinta: jokaisen generoidun tokenin kohdalla mallin on kiinnitettävä huomio kaikkiin sitä edeltäviin tokeneihin, joten laskenta- ja muistikustannus kasvaa kontekstin kasvaessa, vaikka attention-arvot tallennetaan KV-cacheen. Kontekstin pienentäminen 256 000:sta 16 000 tokeniin nosti tulostokenien läpäisyä 3,6-kertaisesti (GLM 5.2), 5,6-kertaisesti (Kimi K2.6) ja 7-kertaisesti (Qwen 3 Coder Next) H100-GPU:illa.
- Tutkimus erottaa kaksi tehtävätyyppiä: pitkän horizonin tehtävät, joissa agentti kasvattaa historiaa monivaiheisen työn aikana, ja pitkät syötteet, joissa malli saa kerralla suuren dokumenttiaineiston yhtä tehtävää varten.
- Kynnyspohjainen tiivistys toimii niin, että kun agentin historia saavuttaa esiasetetun kynnyksen (esim. 16 000 tokenia), historia tiivistetään ja keskustelu jatkuu puhtaalta pohjalta alkuperäisillä ohjeilla ja tallennetulla tilalla. SWE-bench Verifiedissä Claude Opus 4.5 ratkaisi 70 % tehtävistä ilman tiivistystä ja 74,8 % parhaalla asetuksella; GPT-5.6 Sol paransi 84,4 %:sta 88,8 %:iin.
- Kehittäjäopetus: älä tunge kaikkea mallin kontekstiin, vaan pidä siinä vain agentin seuraavaa askelta varten tarpeellinen minimi ja suunnittele historian tiivistäminen osaksi agenttiarkkitehtuuria.

## Liite: Gmail-aihe
🧠 Nvidia Shows How to Cut AI Context Without Sacrificing Accuracy

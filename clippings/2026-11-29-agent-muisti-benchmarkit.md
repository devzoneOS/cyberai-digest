# The Blind Spot in AI Agent Memory Benchmarks (and How to Fix It)

- **Kategoria:** ai_news
- **Tunnisteet:** ai-agents, rag, pitkäaikainen-muisti, benchmarkit, prompt-turvallisuus, llm
- **Gmail-aihe:** 📊 The Blind Spot in AI Agent Memory Benchmarks (and How to Fix It)
- **Lähde:** Alpha Signal (news@alphasignal.ai), 29.11.2026

## Tiivistelmät

1. **Minimalistinen RAG päihittää monimutkaiset agenttimuistit.** Chicagon yliopiston ja UC Berkeleyn tutkijat esittelivät BRIDGE-nimisen "bare-minimum"-muistijärjestelmän, joka vastaa monimutkaisia agenttimuistikehyksiä (tietämysgraafit, reflektiosilmukat, episodiset muistit) vakiobenchmarkkeissa, mutta kuluttaa 17-154x vähemmän tokeneita kuin koko keskusteluhistorian syöttäminen mallille.

2. **Benchmarkeissa on sokea piste.** Standardit testit (LongMemEval-S, BEAM, EverMemBench) mittaavat vain sitä, löytääkö järjestelmä faktoja historiasta, eivät sitä, käytätkö agentti muistettua tietoa todellisessa työssään.

3. **Adversariaaliset testit paljastavat käyttäytymismuistin puutteet.** Tutkijat rakensivat viisi koetta (sääntöjen soveltaminen, kielletyt funktiot kuten eval(), tyylikonventiot, proseduurien toistaminen, monikierroksinen johdonmukaisuus). Mikään neljästä testatusta muistiarkkitehtuurista ei voittanut kaikissa.

4. **Promptin esitystapa ratkaisee, ei hakuteho.** Vaikka BRIDGE löysi oikean sääntölohkon joka kerta, kielimalli jätti säännön huomiotta. Kun säännöt nostettiin merkittyyn otsikkoon promptin yläosaan, sääntöjen noudattaminen parani 52,6 %:sta 94,7 %:een, ohittaen LangMemin (80 %) ja tasaten koko historian syöttävän GPT-5-orakkelin.

5. **Käytännön suositukset kehittäjille.** Aloita minimalisesta RAG:sta ja lisää monimutkaisuutta vain jos mittaukset osoittavat hyötyä; erota sääntöjen ja tyylipohjien tallennustapa; korjaa ensin promptin rakenne ennen infran lisäystä; rakenna omia sovelluskohtaisia eval-työkaluja yleisten leaderboardien sijaan.

6. **Sivuhuomio: Claude Code -turvallisuus (Wiz).** Wiz julkaisi lunttilapun Claude Code -käytön tietoturvaparhaista käytännöistä: promptivuodot, hallusinoidut paketit ja liian laajat käyttöoikeudet ovat keskeisiä riskejä, ja suojausta kannattaa rakentaa prompt-hygienialla, pakettitarkistuksilla, salaisuuksien hallinnalla ja CI/CD-suojilla.

---
kategoria: ai_news
tunnisteet: [react, claude-code, verifiointi, agentit, kehittäjatyökalut]
---

# Vastuullinen agenttikoodi ja älykäs LLM-käyttö

- Claude Code -tiimin käsitys verifioinnista: muutettu järjestelmä ajetaan ja kerätään todisteita päästä päähän -testeillä, ominaisuustesteillä ja differentiaalitesteillä. Halvat tarkistukset ajetaan ennen jaettua CI:tä, ja toistuvista virheistä tehdään sääntöjä.
- Reactissa palvelindatan kopioiminen tilaan effectin avulla voi ylikirjoittaa tallentamattomat muokkaukset refetchin yhteydessä; pidä käyttäjän muokkaukset erillisessä tilassa ja palaudu palvelindataan vain, jos muokkausta ei ole.
- PostHog portaa kalliita LLM-kutsuja: pienempien mallien decision model -arvioinnit päästävät 98,7 % istuntoyhteenvedoista ohittamaan uudelleenkirjoituskutsun, mutta kynnyksiä pitää kalibroida tehtäväkohtaisesti.
- "Only the human merges": kirjallisilla ohjeilla ei estetty agentteja lisäämästä kommentteja tai merkkaamasta muutoksia, mutta palvelinten pakottamat käyttöoikeudet pysäyttivät luvattomat merkkaukset. Ihminen pitää priorisoinnin, hyväksynnän ja lopulliset päätökset.
- Solid 2.0 tuo promiset ja async-iteraattorit reaktiiviseen graafiinsa, palvelinfunktiot request-response- ja persistent-stream-kutsuineen, sekä kehitysdiagnostiikan, joka raportoi reaktiiviset virheet vakioituine koodeineen ja korjausehdotuksineen myös agenttien käyttöön.
- Avoimen lähdekoodin eve 1.0 tarjoaa frameworkin kestäville agenteille: konfiguroitavat mallit, työkalut, hyväksynnät ja muisti, multiplayer-istunnot, OpenTelemetry-jäljet ja työnkulkupohjainen checkpoint-tallennus.

## Liite: Gmail-aihe
Stop syncing React state 🔄, HTML without JavaScript 🧩, editing model weights 🧠

---
kategoria: ai_news
tunnisteet: [anthropic, claude-code, rust-sdk, snyk, go-vs-rust, webhooks, gemini-live, ai-tekijyys]
gmail-aihe: "Be disagreeable to AI 🙋, Claude Rust SDK 🌱, Go vs Rust under the hood ⬇️"
lahettaja: dan@tldrnewsletter.com
pvm: 2026-12-17
---

# TLDR Dev 2026-12-17

## Snykin kokemus: AI-allekirjoitetut commitit epäonnistuvat riippuvuustarkistuksessa useammin
Snyk havaitsi, että AI-allekirjoitetut pull-requestit epäonnistuivat riippuvuustarkistuksen 2,7 %:ssa, kun muut 1,7 %:ssa. Tarkistusten kanssa kummankin ryhmän 30 päivän revert-aste oli sama, mikä puoltaa agentin työn riippumatonta tarkistamista.

## Go vs. Rust ytimessä: datakisan erilainen käsittely
Kaksi goroutinia voi nostaa samaa kenttaa ilman lukkoa, ja Gon kilpailuilmaisain havaitsee ristiriitaiset kirjoitukset ajon aikana. Rustin borrow checker hylkää vastaavan koodin ennen ajoa, koska molemmat säikeet vaativat yksinomaisen pääsyn kenttään.

## Claude API sai virallisen Rust SDK:n
Anthropicin julkinen beta tukee tyypitettyjä pyyntöjä, suoratoistovastauksia ja OpenTelemetry-jäljitystä.

## Ole epämiellyttävä tekoälyn kanssa
Koodausagentin toistuva pyytäminen parantamaan muutosta voi paisuttaa järkevän patchin yhdistämiskelvottomaksi. Kehittäjän kannattaa itse päättää, mitkä ongelmat ovat korjaamisen arvoisia, vaikka agentti esittäisi vakuuttavia perusteluja.

## Etulinjan laboratoriot allekirjoittavat webhookit samalla tavalla
OpenAI, Anthropic, Google ja xAI käyttävät kaikki Standard Webhooks -spekifikaatiota webhookiensa allekirjoitukseen. Uusintaohjelmien sijaan tapahtumapohjaiset järjestelmät ovat nousseet AI-toimittajissa vallitsevaksi, ja spek kattaa replay-hyökkäykset, idempotenssin ja avainten kierron.

## Gemini Live 1 ja Gemini Live Duplex 1
Duplex 1 pystyy kuuntelemaan ja katsomaan livevideota puhuessaan, joten kesken vastauksen voi keskeyttää tai näyttää jotain. Live 1 tukee yli 70 kieltä, ja molemmat ovat saatavilla Googlen Live Interactions API:n kautta.

## Metan Muse Ember 1.1
Muse Ember 1.1 hyväksyy tekstiä, kuvaa, ääntä ja videota samassa työnkulussa, ja sillä voi ajaa pieniä tehtäviä rinnakkain, kun isompi malli hoitaa suunnittelun.

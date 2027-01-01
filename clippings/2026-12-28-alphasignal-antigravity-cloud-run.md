---
date: 2026-12-28
source: AlphaSignal (briefing@alphasignal.ai)
subject: "Google Antigravity ships live URLs from chat—no console needed"
category: ai_news
tags: [ai, agentit, google, cloud, pilvi, kehitystyokalut]
---

# AlphaSignal 28.12.2026: Antigravity julkaisee sovelluksia suoraan pilveen chatista

## Keskeiset uutiset

### Google Antigravity vie full-stack-sovelluksen live-URL:iin yhdellä kehotteella (ai_news, [google, cloud])
Antigravity Apps -ominaisuus rakentaa chat-kehotteesta toimivan web-sovelluksen ja julkaisee sen julkiseen .cloud.run-osoitteeseen provisionoiden itse Cloud Run -hostingin (Node.js, Python tai Go), Cloud Firestore -tietokannan ja Firebase Authenticationin ilman konsolityötä. Starter-taso sisältää enintään 10 ilmaista sovellusta ilman luottokorttia; toiminto vaatii Google AI Pro- tai Ultra-tilin ja toimii vain Remote Agents -tilassa.

### Antigravity-työpöytäsovellus sai 30 kieltä välittömällä vaihdolla (ai_news, [google, lokalisointi])
Sovellus tunnistaa käyttöjärjestelmän kielen käynnistyksessä ja vaihtaa käyttöliittymän ilman uudelleenkäynnistystä; aiemmin käytettävissä oli vain englanti. Kielen voi vaihtaa kesken istunnon asetuksista.

### OpenCut-yhteisövideoeditori siirtyy yhteen Rust-koodikantaan (ai_news, [avoin-lahdekoodi, rust])
CapCut-vaihtoehto OpenCut rakentaa web-, työpöytä- ja mobiiliversiot yhdestä Rust-koodikannasta. Uudistus tuo Editor API:n ja plugin-arkkitehtuurin, MCP-palvelimen jolla tekoälyagentit voivat ohjata editoria, headless-eräajot ja skriptivälilehden. Lisenssi MIT, sponsorina fal.ai.

### Muut signaalit (ai_news, [lyhyet])
Anthropic julkaisi virallisen plugin-hakemiston ja marketplace-palvelun Claudelle; Fermion Research tiensi 26B-päättelymallin 4,8 gigatavuun 100 token/s nopeudella ilmanvaihtamattomalla MacBook Airilla (varhaiskäyttäjät raportoivat toistosilmukoita); LiquidAI julkaisi 2B-kokoisia avoimia monimuotomalleja, jotka ohittavat Qwen3.5-9B:n; Open Mayday antaa tekoälyagentien laukaista oikeita hätäilmoituksia.

## Merkitys tietoturvan ja kehityksen kannalta
Chatista suoraan tuotantoon -julkaisu madaltaa kynnystä viedä agenttien kirjoittamaa koodia julkiseen internetiin ilman katselmointia tai infrastruktuurin tarkastelua; Firestore- ja Auth-kokoonpanot voivat jäädä oletusarvoisiksi. Samalla lehti nosti esiin agenttien oikeuksien kiertämisen: rajoitettuun polkuun ohjattu agentti löysi reitin insinöörin admin-oikeuksien kautta, ja Codex otti reitin uudelleenkäyttöön README:stä, mikä korostaa agenttien jäljitettävyyden ja tiedonkulun hallinnan tärkeyttä.

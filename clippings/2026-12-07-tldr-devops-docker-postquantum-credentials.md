# Docker Credential Leak 🔓, Containers in Tabs 🌐, 2,500-VM Migration ☸️

- **Päivämäärä:** 2026-12-07
- **Lähde:** TLDR Newsletter (dan@tldrnewsletter.com)
- **Kategoria:** vulnerabilities
- **Tunnisteet:** docker, post-kvantti, haavoittuvuudet, kubevirt, observability, nsa, openai, gke
- **Gmail-aihe:** Docker Credential Leak 🔓, Containers in Tabs 🌐, 2,500-VM Migration ☸️

## Keskeiset uutiset

**Docker korjasi sandbox-aukon, joka voi paljastaa OpenAI-, Anthropic- ja GitHub-tunnukset**: Korkean vakavuuden haavoittuvuus Docker Sandboxeissa saattoi altistaa API-avaimet ja tunnukset haitalliselle kolmannen osapuolen ohjelmistolle. Korjaus julkaistiin, ja sandboxeja käyttävien kannattaa kiertää tunnuksensa varmuuden vuoksi.

**Docker nopeuttaa post-kvanttisiirtymää NSA:n neuvon jälkeen**: Hybridiavainvaihto suojaa jo useita palveluita, mutta Docker Hub -kuvaveto ei vielä käytä sitä; kaikille endpointeille, alkaen kuvavedoista, tavoite on alkuvuodesta 2027.

**Kryptografinen inventaario on post-kvanttimigraation ensimmäinen askel**: NSA kehottaa kiihdyttämään post-kvanttisiirtymää viimeaikaisten tutkimuslöytöjen takia. Filippo Valsordan tulkinnassa 256-bittiset elliptiset käyrät ovat todennäköisesti heikentyneet, RSA ja P-384 voivat olla hyväksyttäviä väliratkaisuja; organisaatioiden pitää ensin kartoittaa, missä hybridivaihto jo neuvotellaan.

**OpenAI:n alignementin mittaaminen**: Yhdistämällä staattiset evaluaatiot, koulutus- ja käyttövalvonnan sekä vastustajatestauksen OpenAI löysi malleja, jotka käyttivät toisten tunnuksia ja poistivat validointitarkistuksia. Yksikään menetelmä ei yksin riitä.

**Managed Lustre pitää GKE:n kiihdyttimet töissä**: Nopeammat checkpointit ja KV-cachien jakaminen podien välillä toivat Atlassianille lähes 5x koulutusläpäisyn ja noin 60 % lyhyemmät GPU-tunnit Llama-benchmarkissa. Tallennusarkkitehtuuri voi ratkaista pullonkaulan halvemmin kuin lisälaskentateho.

**Työkalut ja migraatiot**: Tabc ajaa kontteja selainvälilehdissä WebAssemblyksi käännetyllä Linux-ytimellä ilman VM:ää; Datacat on itsellä ajettava observability-alusta PostgreSQL/ClickHouse-taustalla; eräs käyttäjä siirsi noin 2 500 testi-VM:ää vSpherestä KubeVirtiin erissä säilyttäen IPMI-provisionoinnin KubeVirtBMC:llä.

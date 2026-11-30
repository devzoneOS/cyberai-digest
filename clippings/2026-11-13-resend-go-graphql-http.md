---
kategoria: ai_news
tunnisteet: [resend-go, graphql-http-spec, rails-stimulus, mcp-vs-api, gemini-hydrogen]
---

# Resend siirtyy Go:hen ja GraphQL saa HTTP-spesifikaation

- Resend siirsi sähköposti-API:nsa Node.js:stä Go:hen seitsemässä viikossa testaten yhteensopivuutta vastausten, tallennetun datan, idempotenssin ja sisältöjen osalta. 50 %:n rullauksessa mediaan sähköpostilatenssi putosi 58 ms:stä 31 ms:en ja muisti per tehtävä noin 1,3 Gt:sta 180 Mt:een.
- GraphQL over HTTP -spesifikaation ensimmäinen versio standardoi pyyntöjen ja vastausten siirtämisen HTTP:n yli säilyttäen ytimen transport-agnostisena: media-tyyppi application/graphql-response+json tunnistaa kelvollisen GraphQL-vastauksen riippumatta tilakoodista, mikä parantaa yhteensopivuutta ja havainnoitavuutta.
- DNSimple korvasi noin 50 Vue-komponenttia ja jQuery-koodin natiivilla HTML:llä, palvelinrenderöidyillä Turbo Frameilla ja pienillä Stimulus-kontrollereilla: Rubyyn palautetut luvat, hinnoittelu ja virhetila poistivat kolme ylimääräistä kyselyä sivuilta (polku Rails 8.1:een).
- MCP API:n rinnalle, ei päälle: REST- ja MCP-adapterit välttävät liiketoimintalogiikan toisen implementaation ja ylimääräisen sisäisen HTTP-hypyn; esimerkki näyttää inkrementaalisen migraation legacy-API:sta, ja nykyinen tuki eroaa ehdotetuista elicitation- ja durable-task-ominaisuuksista.
- Gemini 4 Hydrogen tähtää nopeaan koodaukseen ja agenttisuoritukseen miljoonan tokenin kontekstiikkunalla ($1,50/M input).

## Liite: Gmail-aihe
Gemini Hydrogen arrives ⚡️, Resend moves to Go 📬, GraphQL gets an HTTP spec 🌐

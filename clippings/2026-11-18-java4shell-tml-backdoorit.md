---
kategoria: cyber_news
tunnisteet: [java4shell, toimittoketjuhyökkäys, onnx-backdoor, mcp-turvallisuus, rce]
---

# Java4Shell, WPPConnect-toimittoketjuhyökkäys ja ML-backdoorit

- Java4Shell: tutkijat löysivät kriittisen (CVSS 4.0: 9.2) muistikorruptiohaavoittuvuuden OpenJDK:n Base64-dekooderista, joka mahdollistaa etäkoodin suorituksen. Haavoittuvuus piilee AVX-512 VBMI-käskyillä optimoidussa kokoonpanokoodissa, ja sille alttiita ovat mm. Atlassian Confluence ja Jira, JFrog Artifactory, Keycloak ja Elasticsearch.
- WPPConnectin npm-paketit ja Docker-kuvat toimitettiin troijalaisina ylläpitäjätilin kautta: haittamoduuli lähetti ympäristömuuttujat, .env-tiedostot ja WhatsApp-istuntotunnukset Telegram-bottiin. Julkaisut tehtiin projektin omalla trusted publishing -työnkululla pätevin SLSA-provenssimerkein, eikä --ignore-scripts suojaa tältä.
- Malicious ONNX-malli (Qwen2-pohjainen) toimi normaalisti, kunnes liipaisinsana sai sen vuotamaan tiedostoja tai muistia ajovalusteesta. Hyökkäys hyväksikäytti ONNX Runtimen parserivirhettä ennen polkutarkistusta; puolustajien tulee päivittää onnxruntimeen v1.27.0+ ja auditoida ladattuja malleja kuin epäluotettavaa lähdekoodia.
- Sign2Shell: Brazilian viisi eniten asennettua digitaalisen allekirjoituksen selainlaajennusta sisälsivät drive-by-RCE-haavoittuvuudet (CVSS 9.6), koska ne sallivat verkkosivustojen valita natiivi-isäntään ladattavat DLL:t ilman polku- tai allekirjoitustarkistuksia.
- BubbleLoader muuttaa laillisia suoritettavia tiedostoja haittaohjelman droppereiksi PNG-resursseihin piilotetulla shellcodella ja vaihtaa tiedoston hajautusarvoa jokaisella ajolla.
- Infoblox vahvisti tietomurron, jossa hyökkääjät pääsivät kansiotietoihin kolmannen osapuolen SharePoint-siirtotoimittajan kautta; tuotteet ja julkaisuprosessit eivät olleet mukana.
- Komentorivityökaluja: mcp-attest testaa MCP-palvelimien todennus- ja valtuutussääntöjä deterministisesti OWASP MCP -testausoppaan mukaan, ja tk mahdollistaa agentille Git-commitin allekirjoittamisen ja SSH-yhteydet ilman salaista avainta agentilla.

## Liite: Gmail-aihe
Java4Shell RCE ☕️, Backdoors Against ML 🚪, NSA Net Disrupted ⛓️‍💥

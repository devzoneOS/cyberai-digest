---
kategoria: cyber_news
tunnisteet: [sigstore, ed25519, docker-vmm, gke, openai-aws, compliance, kubernetes]
gmail_aihe: "Sigstore Signing Flaw 🔓, Faster Docker 🐳, 5,000-Node GKE ☸️"
lahettaja: dan@tldrnewsletter.com
paivamaara: 2026-12-04
---

# TLDR DevOps 2026-12-04

- **Sigstore-signointihaikka (Ed25519)**: Chainguard löysi kryptograafisen bug, joka antoi hyökkääjän väärentää voimassa olevia allekirjoituksia pysyvästi yhdellä varastetulla OIDC-tokenilla: Sigstore hyväksyi Ed25519-käyrän identiteettipisteen julkisena avaimena. Korjaukset julkaistiin Go:lle, Rustille ja Pythonille 22.11.
- **OpenAI ja AWS syventävät yhteistyötä**: Asiakkaat voivat käyttää GPT-6 Cyber-, Sol- ja Luna-malleja Amazon Bedrockilla haavoittuvuuksien etsimiseen, ja OpenAI tarjoaa jopa 25 miljoonan dollarin AWS-krediittejä. JPMorgan Chase käyttää malleja jo red team -työhön.
- **Docker VMM yleistyi**: Uusi virtualisointikerros Docker Desktopin alla antaa jopa 7x nopeammat koodihaut Windowsissa ja palauttaa muistin automaattisesti konttien päättyessä. Siityy vähitellen oletukseksi macOS:issa, Windowsissa ja Linuxissa.
- **GKE skaalautuu 5 000 solmuun itsepalveluna**: Google Kubernetes Engine -klusterit voivat nyt skaalautua 5 000 solmuun alle viidessä minuutissa ilman tukipyyntöä.
- **AWS Assurance (GA)**: AI-käyttöinen compliance-palvelu kartoittaa todisteet yli 15 viitekehykseen (mm. SOC 2, FedRAMP), skannaa yli 600 resurssityyppiä ja tarjoaa MCP-palvelimen agenteille.
- **Zalando: miljardi tapahtumaa päivässä Kubernetesissa**: Fabric Event Streams ulkoistaa tilan lähddejärjestelmään, jolloin connector-podit ovat disposoivia; arkkitehtuuri säilytti kaikki tapahtumat kolmen tunnin Nakadi-katkoksessa, mutta vaatii WAL-levytarkkailun estämään levyn täyttyminen.

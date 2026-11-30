---
kategoria: ai_news
tunnisteet: [gemini-decision-1, github-actions-lukitiedostot, eval-driven-development, nextjs-muisti, opentelemetry]
---

# Next.js-muistivuodon korjaus ja eval-vetoinen agenttien kehitys

- Zepton Next.js-podit pyörivät noin 5 Gt muistissa, koska react-query v3 käynnistää moniminuuttisen välimuistiajastimen jokaiselle palvelimella renderöidylle kyselylle ja Node sitoo ajastimen pyynnön AsyncLocalStorage-kontekstiin, mikä pitää jokaisen valmiin pyynnön muistissa. Palvelinpuolen kyselyissä ääretön cache-aika pysäytti ajastimet ja pudotti podit noin 1,2 Gt:een; sama ansa pätee v5:een, kun hookit asettavat eksplisiittisen gcTimen.
- Eval-driven development: agenttien hienosäätö käsin testatulla promptilla ei paljasta auttaako muutos; LangChain ehdottaa test-driven-tyylistä silmukkaa: kirjoita pass/fail-spesifi, rakenna datasetti ja evaluaattori ennen muutosta ja vertaa kokeita esimerkkeittäin, koska korkeampi keskiarvo voi peittää regressioita. Pidä myös pidätetty setti ylioppimisen varalta ja aja evalit CI:ssä ja tuotantoliikenteessä.
- GitHub Actions -lukitiedostot pitävät työnkuluissa luettavat versiotunnisteet samalla kun nauhoitetaan täsmälliset commitit, joihin ne resolvoituvat. Opas kattaa lukitiedoston generoimisen, Renovate- tai Dependabot-päivitykset ja CI-varmennuksen, jotta työnkulun muutokset eivät pääse ajautumaan hiljaisesti pois kiinnitetyistä versioista.
- Gemini Decision 1 pisteyttää rajattuja valintoja tekstigeneraation sijaan: se arvioi jopa 1 000 kysymystä jaettua teksti-, kuva- ja äänisyötettä vasten kalibroitujen todennäköisyyksien kautta nopeasti ja edullisesti. Lisäksi Sentry ja Anthropic järjestävät workshopin Claude-agenttien jäljittämiseen OpenTelemetryllä.

## Liite: Gmail-aihe
Gemini Decision Model ⚡️, lock your GitHub Actions 🔒, Dropbox side projects 🎨

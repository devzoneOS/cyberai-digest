# DuckDB Scales, Athenan DuckDB-preview ja DataFusion

**Kategoria:** ai_news
**Tunnisteet:** duckdb, aws, athena, datafusion, datadog, apache-doris, analytiikka, embedding, forecasting
**Gmail-aihe:** AWS Bets on DuckDB 🦆, Ask for a Forecast 🔮, Datadog's Distributed DataFusion ⚙️

## Uutiset

- **Amazon Athena pyörii nyt DuckDB:llä previewssä:** jopa kaksi kertaa nopeampi kuin Athena engine v3 ja jopa 50 prosenttia halvempi 100 gigatavun tai suuremmissa kyselyissä. DuckDB on tulossa myös EMR:ään ja Redshiftiin, jolloin DuckDB SQL:stä tulee AWS:n analytiikan yhteinen murre.
- **DuckDB Scales ajaa 100 teratavun TPC-H:n 256 solmulla mediaanissa 57,1 sekunnissa** vasten vuoden takaisen 1,19 tunnin yhden palvelimen ajan; välitulokset vaihdetaan objektitallennuksen tiedostojen kautta.
- **Datadog rakensi DataFusion-pohjaisen hajautetun metriikkakyselymoottorin** AI-aikakauden korkeakardinaliteettikuormiin: 10-kertainen latenssiparannus 4-kertaisella CPU-määrällä, kun tarpeeton datan liikkuminen poistettiin.
- **Apache DataFusion Ballista 56.0.0 paransi hajautettua SQL-suorituskykyä merkittävästi:** TPC-H SF1000:ssa ajoaika laski 502,4 sekunnista 389,4 sekuntiin ja kokeellinen pipelining vielä 252,9 sekuntiin.
- **Analytics Agent Bench (150+ ajoa):** historiallisten analyytikkopäätösten, luotetun SQL:n ja kaivettujen metriikoiden sisällyttäminen nosti agentin tarkkuuden 32 sta 83 prosenttiin, mikä viittaa siihen, että kontekstisuunnittelu tuo enemmän kuin mallipäivitykset.
- **Metaculus lanseerasi Autocastin**, tekoälyennustusagentin, joka muuntaa englanninkieliset kysymykset mitattaviksi ennusteiksi minuuteissa.

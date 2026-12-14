---
kategoria: cyber_news
pvm: 2026-12-14
lahde: TLDR Information Security
gmail_aihe: "HashiCorp halts HCP ☁️, Avant 11M data breach 💳, UK nuclear agency hack ☢️"
tunnisteet: [hashicorp, tietomurto, CVE-2026-142748, ransomware, data breach, post-quantum, tekoäly-turvallisuus]
---

# TLDR Information Security 14.12.2026

- **HashiCorp keskeytti HCP Terraformin** 9.12. paljastuneen luvattoman pääsyn jälkeen, joka seurasi 5.12. varastettuja CI/CD-tunnuksia. Ei ole selvitetty, miten hyökkääjä pääsi sisään tai pääsikö hän asiakkaiden salaisuuksiin. Itse hallinnoidut Vault, Terraform ja muut tuotteet eivät ole vaarassa.
- **Kriittinen Windows-haavoittuvuus CVE-2026-142748 (NemesIIS) on massahyödynnettynä**: ASP.NET-haavoittuvuus (CVSS 9.8) laajeni hyödynnöksi tunneissa; Huntress raportoi yli 3 000 vaikutettua palvelinta 2 724 organisaatiossa. Hyökkääjät varastavat pilvisalaisuuksia, asentavat webshelleja ja Mallox-kiristysohjelmia; webshell-persistentoituu korjauksen jälkeenkin.
- **Avantin tietomurto paljasti 11 miljoonan ihmisen henkilötiedot**: hyökkäys tehtiin toimittajan tunnuksilla mahdollisesti jo 8.4. alkaen. Diar sisältää Yhdysvaltain sosiaaliturvatunnuksia, pankkitunnuksia ja korttitietoja; Avant kieltäytyi lunnailusta.
- **Android 17 ja Pixel 11 rakentavat post-kvantumin perustan**: Google laajentaa laitteistotukia koko ekosysteemiin ja neuvoo kehittäjiä ottamaan käyttöön hybridikryptografia ja varautumaan CA-avainten vaihdoksiin TLS:ssä.
- **Mozilla löysi GPT-6 Cyber -työnkululla 146 Firefox-haavoittuvuutta** kolmessa viikossa, mukaan lukien 17 korkean vakavuuden.putki yhdistää fuzzing-työkalut, tekoälyvarmistuksen ja ihmiskatselmoinnin.
- **Avoin lähdekoodi**: Cleat skannaa agenttitaitojen SKILL.md-riippuvuuksia ja loop tekee Kubernetes-pohjaisia LLM-penetraatiotestejä.

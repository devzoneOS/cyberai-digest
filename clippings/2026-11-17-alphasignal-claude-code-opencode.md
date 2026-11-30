---
kategoria: ai_news
tunnisteet: [claude-code, iphone-duo, opencode, rust, gcloud-a5x, liquidai]
---

# Claude Code taittaa iPhone Duo -asetteluja ja OpenCode:n Rust-uudelleenkirjoitus

- Claude Code ajaa nyt iPhone Duon simulaattoria suoraan chatin vieressä: se taittaa ja avaa laitteen itse ja tarkistaa, miten asettelu kestää jokaisessa asennossa (taitettuna, auki, puoliksi taivutettuna). Se asentaa Applen App Resizability -taidon, joka skannaa projektin asetteluongelmat, ehdottaa korjaukset ja varmistaa ne simulaattorissa (vaatii macOS:n ja Xcode 27.1+).
- OpenCode Browse v0.1.0 on kirjoitettu kokonaan uudelleen Rustilla: muistinkäyttö putosi noin 190 MB:sta 5,6 MB:hen istuntoa kohti (25x), binääri kutistui 23x 4,3 megatavuun, ja Playwright-riippuvuus poistui. Selaintyökalut paljastetaan agentille suoraan MCP-työkaluina, ja agentti voi avata URL:n, kaavata listan, silmukoida ja jatkaa käyttäjän oikealla selaimella olemassa olevine kirjautumisineen; toimii Claude Coden, Cursorin, Codexin ja Zedin kanssa.
- Google Cloudin A5X-instanssit (NVIDIA Vera Rubin) skaalautuvat yhdestä 72 GPU:n rackistä 80 000 GPU:hen yhdessä datasentrissä ja lähes miljoonaan asti kohteiden välillä; yleisesti saatavilla, kuudennen sukupolven NVLink yhdistää 72 Rubiniä yhdeksi kiihdyttimeksi.
- LiquidAI julkaisi decision-malleja, jotka lukevat, paikantavat ja poimivat tekstistä, kuvista ja audiossa.
- Signaaleja: OpenAI-tutkimuksen mukaan ChatGPT lähes kaksinkertaisti 1 800 akateemisen tutkijan tuottavuuden; Brandon Amos paljasti hiljaisia numeerisia virheitä KL- ja JSD-divergenssilaskennassa, jotka korruptoivat gradientteja koulutusputkissa; avoimen lähdekoodin vietnamilainen TTS kloonaa ääniä 115 ms:ssa kuluttaja-GPU:lla; Nvidia julkaisi ilmaisen 4 GB:n mallin, joka toimii täysin offline-moodissa millä tahansa kannettavalla.

## Liite: Gmail-aihe
📱 Claude Code folds iPhone Duo layouts; OpenCode cuts memory 25x

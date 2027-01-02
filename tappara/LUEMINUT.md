# Tappara-vahti

Seuraa Tapparan Liiga-pelejä (liiga.fi) ja lähettää puhelimeen ilmoituksen, kun Tappara häviää: lopputulos, eniten miinuksia kerännyt pelaaja ja maalivahdin torjunta-% ilkkuvaan sävyyn (viestipohja arvotaan listasta). Maali-ilmoitukset saa päälle asetuksista.
Ilmoituksessa on valmis viesti: napauta **Lähetä WhatsAppiin**, valitse kaveri ja lähetä.

- Ajo: GitHub Actions, työnkulku *Tappara-vahti*, neljä kertaa päivässä klo 15.07, 17.07, 19.07 ja 21.07, koska GitHub voi käynnistää ajon myöhässä; pelipäivänä ajo jää seuraamaan peliä (aiemmin päättyneestä pelistä raportti heti). Kustakin pelistä tulee vain yksi raportti. Pelin aikana tarkistus 2 min välein.
- Puhelin: ntfy-sovellus (Play Kauppa), tilaa sama aihe kuin repon salaisuudessa `NTFY_TOPIC`
  (Settings → Secrets and variables → Actions).
- Asetukset ja viestipohjat: `asetukset.json` (muokattavissa suoraan GitHubissa puhelimella).
  Paikat viesteissä: {koti} {vieras} {k} {v} {tekija} {era} {aika} {vastustaja} {lisa} {tilastot} {miinukset} {maalivahti}
- Testi-ilmoitus: Actions → Tappara-vahti → Run workflow → tila `testi`.

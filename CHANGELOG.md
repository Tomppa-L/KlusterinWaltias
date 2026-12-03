# Muutosloki

Versiointi noudattaa [Semantic Versioning](https://semver.org/lang/fi/) -käytäntöä.

## [1.0.0] – 2026-12-03

Ensimmäinen julkinen versio.

### Peli
- 15 tasoa neljässä vaiheessa:
  - **Tasot 1–5:** oikea komento tilanteeseen. Väärät vaihtoehdot ovat oikeita komentoja väärässä tilanteessa.
  - **Tasot 6–10:** oire- ja seurauskysymykset, joissa on oikeat tulosteet (ImagePullBackOff, Pending, OOMKilled, EACCES, route 503, drain, delete project, SCC).
  - **Tasot 11–15:** komento kirjoitetaan itse. Tarkistus on joustava, ja jos vastaus on lähellä, peli kertoo, mikä puuttuu.
- 24 kysymystä, joista jokaiseen peliin arvotaan 15.
- Pelitila, jossa turvatasot ovat 5 ja 10, sekä harjoitustila ilman pudotusta.
- Apukeinot: Poista kaksi (kirjoitustasoilla Näytä alku), Kysy mentorilta ja Vaihda kysymys.
- Pistepalkki näyttää varmistetut pisteet, tavoitteen ja väärän vastauksen seurauksen ennen vastaamista.
- Loppuruutu kertoo pisteiden syyn ja tulokset jaettuna kolmeen osa-alueeseen.
- Väärän vastauksen jälkeen peli kertoo, miksi juuri valittu vaihtoehto oli väärä.

### Avoin beta ja palaute
- BETA-merkintä ja palautepalkki pelin yläosassa.
- Jokaisen kysymyksen jälkeen linkki "Ilmoita ongelmasta tässä kysymyksessä". Kysymyksen tunnus, oma vastaus ja oikea vastaus täyttyvät GitHub-lomakkeeseen valmiiksi.
- Pelin lopussa linkki palautekyselyyn, johon tulos täyttyy valmiiksi.
- GitHubin palautelomakkeet: ongelma kysymyksessä, yleinen palaute sekä uusi kysymys tai ominaisuus.
- Kysymyksillä on pysyvät tunnukset (K01–K24).

### Ulkoasu
- Oma visuaalinen ilme: tumma keikkalava, kitarataustakuva, kulta- ja syaanikorostukset sekä Barlow- ja JetBrains Mono -fontit.
- Peli vasemmalla ja taustakuva oikealla. Kapeilla näytöillä kuva himmenee taustaksi.

### Labra
- Kahdeksan käytännön tehtävää OpenShift Local -ympäristössä: julkaisu, skaalaus, kaksi tahallista rikkomista ja korjausta, konfiguraatio ja oikeudet, node-debug, cordon ja siivous.
- Edistyminen tallentuu selaimeen.

### Laatu
- Sisältö tarkistettu Red Hat- ja Kubernetes-dokumentaatiota vasten.
- Testattu Chromella neljällä näyttökoolla (390, 768, 1366 ja 1920 px). Sivu ei leviä vaakasuunnassa, eikä JavaScript-virheitä esiintynyt.

### Tunnetut rajoitukset
- Labran komentoja ei ole vielä ajettu oikeassa OpenShift Local -klusterissa.
- Peliä ei ole testattu Safarilla, Firefoxilla eikä oikeilla mobiililaitteilla.
- Komennot on tarkistettu OpenShift 4 -dokumentaatiota vasten.

## Suunnitteilla
- Labran läpiajo OpenShift Local -ympäristössä ja mahdollisten virheiden korjaus.
- Testaus iPhonella ja Androidilla.
- Virheilmoitukset ja kysymysehdotukset: https://github.com/Tomppa-L/KlusterinWaltias/issues

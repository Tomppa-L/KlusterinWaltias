# Klusterin Waltias

Selainpeli, joka valmistaa OpenShift®-työhön neljässä vaiheessa: tunnista, diagnosoi, kirjoita ja tee itse.

**Pelaa:** https://tomppa-l.github.io/KlusterinWaltias/

**Versio:** 1.0.0, katso [CHANGELOG.md](CHANGELOG.md). Virheet ja kysymysehdotukset: [Issues](https://github.com/Tomppa-L/KlusterinWaltias/issues).

## Avoin beta: palautteesi ohjaa kehitystä

Peli julkaistaan keskeneräisenä tarkoituksella. Se kehittyy pienin askelin siihen suuntaan, johon pelaajien palaute sen vie.

- **Pelissä:** jokaisen kysymyksen jälkeen on linkki *Ilmoita ongelmasta tässä kysymyksessä*. Kysymyksen tunnus, oma vastauksesi ja oikea vastaus täyttyvät valmiiksi.
- **Pelin lopussa:** *Kerro, miltä peli tuntui* -kysely vie noin 2 minuuttia.
- **Ideat:** uudet kysymykset, aiheet ja labratehtävät voi ehdottaa [Issues-sivulla](https://github.com/Tomppa-L/KlusterinWaltias/issues/new/choose).

Palautteen antaminen vaatii GitHub-tilin. Peli ei kerää mitään tietoa pelaajista: kaikki palaute on sitä, minkä itse lähetät.

### Näin palaute muuttuu peliksi

1. **Triage viikoittain.** Jokainen issue saa tunnisteen: `kysymys`, `palaute` tai `idea`.
2. **Virheet ensin.** Väärä tieto korjataan heti patch-versiona (1.0.1, 1.0.2 ...).
3. **Pienet lisäykset tiheästi.** Uudet kysymykset ja ominaisuudet julkaistaan minor-versioina (1.1.0, 1.2.0 ...), yksi asia kerrallaan.
4. **Jokainen muutos kirjataan** [CHANGELOGiin](CHANGELOG.md) ja liitetään siihen issueen, josta se lähti.

## Mitä peli harjoittaa

| Tasot | Tyyppi | Mitä opit |
| --- | --- | --- |
| 1–5 | Tilanne | Valitset oikean komennon tilanteeseen. Väärät vaihtoehdot ovat oikeita komentoja väärässä tilanteessa, esimerkiksi `delete pods --all` vs. `rollout restart`. |
| 6–10 | Oire ja seuraus | Tulkitset `oc get` -, `describe`- ja lokitulosteita (ImagePullBackOff, Pending, OOMKilled, EACCES, 503) ja arvioit, mitä komento tekee tuotannossa. |
| 11–15 | Kirjoita itse | Kirjoitat komennon tyhjään kehotteeseen. Tarkistus on joustava: valintojen järjestys, `deploy/web` tai `deployment web` ja `-p` tai `--previous` hyväksytään. Jos komento on lähellä, peli kertoo, mikä puuttuu. |
| Labra | Käytäntö | Kahdeksan tehtävää OpenShift Local -ympäristössä: julkaise, skaalaa, riko, diagnosoi, korjaa ja siivoa. Edistyminen tallentuu selaimeen. |

Väärän vastauksen jälkeen peli kertoo, miksi valittu vaihtoehto oli väärä. Jokaisen kysymyksen jälkeen saat komennon kopioitavaksi.

**Pelitila:** väärä vastaus päättää pelin, ja turvatasot ovat 5 ja 10. **Harjoitustila:** kaikki 15 kysymystä käydään läpi. **Apukeinot:** Poista kaksi (kirjoitustasoilla Näytä alku), Kysy mentorilta ja Vaihda kysymys.

## Julkaisu GitHub Pagesiin

1. Luo GitHubiin uusi julkinen repo nimeltä `KlusterinWaltias`.
2. Lataa `index.html`, `tausta.jpg`, `tausta-pieni.jpg`, `README.md`, `CHANGELOG.md`, `LICENSE` ja kansio `.github` repon juureen (Add file → Upload files; vedä kansio selainikkunaan). Jos kansion lataus ei onnistu, luo palautelomakkeet yksitellen kohdasta Add file → Create new file ja anna tiedostonimeksi esimerkiksi `.github/ISSUE_TEMPLATE/kysymys.yml`.
3. Avaa Settings → Pages. Valitse Source: Deploy from a branch, Branch: `main`, kansio `/ (root)` ja tallenna.
4. Peli julkaistaan noin minuutissa osoitteeseen https://tomppa-l.github.io/KlusterinWaltias/.
5. Tee julkaisu: Releases → Draft a new release → tagi `v1.0.0` ja kuvaukseksi CHANGELOGin 1.0.0-osio.

## Kysymysten lisääminen

Kysymykset ovat `index.html`-tiedoston `Q`-taulukossa. Monivalinta (tasot 1 ja 2):

```js
{d:2, k:"Oire", q:"Kysymys", out:"tuloste, jossa <korostus>",
 o:["oikea", "väärä 1", "väärä 2", "väärä 3"],
 w:[, "miksi väärä 1 on väärin", "...", "..."],
 h:"vihje", ex:"selitys", c:"kopioitava komento"}
```

Kirjoitettava (taso 3): `start` on komennon alun säännöllinen lauseke, ja `parts` luettelee pakolliset osat. Osat voivat olla missä järjestyksessä tahansa, ja jokaisella on nimi palautetta varten:

```js
{d:3, t:1, q:"Skaalaa web viiteen.", head:"oc scale", ans:"oc scale deployment/web --replicas=5",
 start:/^oc scale(\s|$)/, parts:[DEP("web"), [/(^|\s)--replicas[= ]5(\s|$)/, "--replicas=5"]], h:"vihje", ex:"selitys"}
```

Kysymysten tunnukset (K01, K02 ...) muodostuvat järjestyksestä, joten lisää uudet kysymykset aina taulukon loppuun. Silloin palautteiden tunnukset pysyvät oikeina. Jokaisella tasolla pitää olla vähintään 6 kysymystä, jotta Vaihda kysymys -apukeinolle jää varakysymyksiä.

## Huomio

Klusterin Waltias on epävirallinen harjoituspeli, eikä sillä ole yhteyttä Red Hat, LLC -yhtiöön. Tavaramerkkejä käytetään vain tunnistamiseen. Komennot on tarkistettu OpenShift 4 -dokumentaatiota vasten.

*OpenShift is a trademark of Red Hat, LLC, registered in the United States and other countries. Klusterin Waltias has no affiliation with Red Hat, LLC.*

## Tunnetut rajoitukset

- Labran komennot on tarkistettu dokumentaatiota vasten, mutta niitä ei ole vielä ajettu oikeassa OpenShift Local -klusterissa. Ilmoita Issuesissa, jos jokin askel ei toimi.
- Peli on testattu Chromella neljällä näyttökoolla (390–1920 px). Safari- ja Firefox-testaus puuttuu.

## Lisenssi

MIT, katso [LICENSE](LICENSE).

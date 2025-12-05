# Oppimispäiväkirja: Git projektissa

__Mitä hyötyä voisi olla versionhallinnasta, jos kehität projektia yksin?__

Versionhallinnasta on paljon hyötyä myös yksin kehittäessä:
- **Muutoshistoria**: Voit palata aikaisempiin versioihin, jos jokin menee pieleen
- **Varmuuskopiointi**: Etärepositorion (esim. GitHub) avulla koodi on tallessa pilvipalvelussa
- **Kokeilun vapaus**: Voit kokeilla uusia ideoita omissa haaroissa ilman pelkoa alkuperäisen koodin rikkoutumisesta
- **Dokumentaatio**: Commit-viestit toimivat muutoslogina ja auttavat muistamaan mitä on tehty ja miksi
- **Työskentely eri laitteilla**: Voit helposti jatkaa työskentelyä eri koneilla

__Mitä hyötyä voisi olla versionhallinnasta, jos projektissa on useita kehittäjiä?__

Tiimiprojekteissa versionhallinta on välttämätön:
- **Samanaikainen työskentely**: Useat kehittäjät voivat työskennellä samaan aikaan eri ominaisuuksien parissa
- **Konfliktien hallinta**: Git auttaa tunnistamaan ja ratkaisemaan tilanteita, joissa kaksi henkilöä on muokannut samaa kohtaa
- **Koodikatselmointi**: Pull requestien avulla tiimi voi tarkistaa toistensa koodia ennen yhdistämistä
- **Vastuullisuus**: Nähdään kuka on tehnyt mitäkin muutoksia ja milloin
- **Haarat ominaisuuksille**: Jokainen voi kehittää omaa ominaisuuttaan erillään, kunnes se on valmis yhdistettäväksi

__Miten järjestäisit projektitiimin versionhallinnan 3-4 hengen ohjelmistoprojektikurssilla? Laadi tiimiläisille lyhyt ohje, miten projektissa toimitaan.__

## Tiimin Git-ohje

### Perusperiaatteet
1. **Main-haara on pyhä** - älä koskaan tee committeja suoraan mainiin
2. **Yksi ominaisuus = yksi haara** - luo uusi haara jokaiselle tehtävälle

### Työnkulku
1. Hae uusimmat muutokset: `git pull origin main`
2. Luo uusi haara: `git checkout -b feature/ominaisuuden-nimi`
3. Tee muutokset ja committaa: `git add .` ja `git commit -m "Kuvaava viesti"`
4. Puske haara GitHubiin: `git push origin feature/ominaisuuden-nimi`
5. Luo Pull Request GitHubissa
6. Pyydä tiimikaveria tarkistamaan koodi
7. Hyväksynnän jälkeen yhdistä mainiin

### Commit-viestit
- Kirjoita selkeästi mitä muutos tekee
- Ohjeet hyviin commit viesteihin: https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/

### Konfliktin sattuessa
- Keskustele tiimin kanssa ja ratkaise yhdessä.

__Kommenttini opintojaksosta, esim. sisällöstä, materiaalista, työmäärästä, hyödyllisyydestä, työmäärästä. Mitä toivoisit olevan enemmän, mitä vähemmän?__

Opintojakso oli hyödyllinen ja käytännönläheinen. Git on olennainen työkalu ohjelmistokehityksessä, joten tämän osaaminen on tärkeää työelämässä. Harjoitukset olivat sopivan haastavia ja auttoivat ymmärtämään komentojen toimintaa käytännössä. Työmäärä oli kohtuullinen. Erityisesti hajautetun gitin ja merge-toimintojen harjoittelu oli arvokasta oppimisen kannalta.

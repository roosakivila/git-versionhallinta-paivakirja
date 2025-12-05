# Oppimispäiväkirja: Hajautettu git

__Mikä osion tehtävissä oli vaikeaa ja mikä helppoa? Mikä auttoi minua oppimaan? Miten selvitin esteet, jotka vaikuttivat tehtävän suorittamiseen?__

Harjoituksessa opin käyttämään Gitiä hajautetusti etärepositorioden kanssa. Tärkeä oppi oli ymmärtää ero `git fetch` ja `git pull` komentojen välillä: fetch hakee muutokset mutta antaa tarkistaa ne ensin, kun taas pull hakee ja yhdistää automaattisesti. Fetch antaa enemmän kontrollia, mutta pull on nopeampi käyttää. Repositorion synkronointi GitHubin kanssa onnistui hyvin! 

## Osiossa käyttämäni Git-komennot

| Komento | Kuvaus |
| --------| ------ |
| git remote add origin \<url\> | Lisää etärepositorion |
| git remote -v | Näyttää etärepositoriokonfiguraation |
| git push -u origin main | Lähettää main-haaran GitHubiin |
| git fetch | Hakee muutokset etäreposta (EI yhdistä) |
| git checkout origin/main | Katsoo etähaaran sisällön (detached HEAD) |
| git merge origin/main | Yhdistää etähaaran muutokset paikalliseen |
| git pull | = fetch + merge yhdellä komennolla |

<h1>Habit-Tracker</h1>

Tärkeää!!! Tein tämän sovelluksen tietokannat ja web-ohjelmointi kurssilla. Kloonasin sen tähän ja muokkasin sen tälle kurssille sopivaksi.

<h2>Sovelluksen toiminnot:</h2>

## Sovelluksen toiminnot

- Käyttäjä pystyy luomaan tunnuksen ja kirjautumaan sisään sovellukseen.
- Käyttäjä pystyy lisäämään uusia tapoja sekä muokkaamaan ja poistamaan lisäämiään tapoja.
- Käyttäjä näkee kaikki sovellukseen lisätyt tavat etusivulla.
- Käyttäjä pystyy hakemaan tapoja otsikon tai luokittelun perusteella.
- Käyttäjäsivu näyttää tilastoja (suorituskertojen määrä, paras putki) ja käyttäjän lisäämät tavat.
- Käyttäjä pystyy valitsemaan tavalle luokittelun (urheilu, hyvinvointi, terveys, oppiminen, työ, harrastus) ja vaikeustason (helppo, neutraali, vaativa).
- Käyttäjä pystyy merkitsemään suorituksia kalenterista klikkaamalla päivää.
- Streak (putki) laskee, montako päivää putkeen käyttäjä on suorittanut tiettyä tapaa.
- Streak katkeaa, jos käyttäjä jättää yhdenkin päivän merkkaamatta.
- Käyttäjä voi merkitä suorituksen jälkeenpäin kalenterista, jos on unohtanut merkitä sen aiemmin.
- Käyttäjä voi osallistua muiden käyttäjien luomiin tapoihin painamalla "Osallistu"-nappia.
- Vain tavan omistaja ja osallistujat voivat lisätä kommentteja ja motivaatiomuistiinpanoja.
- Tavan luoja ei näy osallistujien määrässä.
- Käyttäjä voi jättää motivaatiorepliikkejä ja kommentteja muiden tapoihin.
- Kommentit ja muistiinpanot ovat enintään 30 merkkiä pitkiä, ja sovellus estää fyysisesti kirjoittamasta enempää.
- Sovellus estää tyhjien kommenttien ja muistiinpanojen lähettämisen.
- Käyttäjä voi poistaa omat kommenttinsa ja muistiinpanonsa.
- Käyttäjä voi poistua osallistumasta tapaan "Poistu"-napilla.



<h2>Sovelluksen asennus</h2>

Ohjeet toimivat macOS- ja Linux-ympäristöissä. Tarkista ensin, että Python ja SQLite ovat käytettävissä:

<h3>Mene terminaaliin ja laita:</h3>

```bash
python3 --version

sqlite3 --version
```

<h3>Kloonaa repositorio ja siirry sen hakemistoon:</h3>

```bash
git clone https://github.com/sofiasmorodina5/csb-project1-habit-tracker.git

cd csb-project1-habit-tracker
```

<h3>Luo virtuaaliympäristö ja asenna Flask:</h3>

```bash
python3 -m venv venv

source venv/bin/activate

python3 -m pip install -r requirements.txt

sqlite3 database.db < schema.sql
```

<h3>Käynnistä sovellus:</h3>

```bash
flask run
```


<h3>Sovellusta voi käyttää osoitteessa:</h3>

```bash
http://127.0.0.1:5000
```


<h3>Sovelluksen asennus (Windows)</h3>

Tarkista ensin, että Python on käytettävissä. Avaa PowerShell:</h3>

```bash
python --version
sqlite3 --version
```


<h3>Kloonaa repositorio ja siirry sen hakemistoon:</h3>

```bash
git clone https://github.com/sofiasmorodina5/csb-project1-habit-tracker.git
cd csb-project1-habit-tracker
```


<h3>Luo virtuaaliympäristö ja asenna riippuvuudet:</h3>

```bash
python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
sqlite3 database.db < schema.sql
```


<h3>Käynnistä sovellus:</h3>

```bash
flask run
```


Sovellusta voi käyttää osoitteessa:
http://127.0.0.1:5000

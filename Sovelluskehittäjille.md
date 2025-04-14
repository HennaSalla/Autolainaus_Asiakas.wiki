# Sovelluksen rakenne

Sovellus on **Python 3.12** -versiolla kirjoitettu **PySide6**-sovellus. Sovellus on muutettu ajettavaksi tiedostoksi **PyInstaller**-ohjelmalla ja siitä on tehty **NSIS**-asennus. Sovelluksen lähdekoodi on tallennettu tähän repositorioon. Mukana ovat myös PyInstallerin ja NSIS:n konfiguraatiotiedostot. Lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista:

| Tiedosto tai hakemisto | Käyttötarkoitus |
| --- | --- |
`user.py` | Varsinainen ohjelma
`user_ui.py` | Sovelluksen käyttöliittymä python-muodossa
`user.ui` | Sovelluksen käyttöliittymä QtDesigner-muodossa
`userUiResources_rc.py` | Sovelluksen resurssit, kuten kuvakkeet, Python-muodossa
`userUiResources.qrc` | Sovelluksen resurssit, kuten kuvakeet QtDesigner-muodossa
`currentCar.png` | Tiedosto, johon tallenetaan lainattaessa tietokannasta haettu auton kuva
`settings.json` | Tietokantayhteyden asetukset
`lendingModules` | Hakemistossa on sovelluksen käyttämät Python-moduulit
`uiPictures` | Käyttöliittymään liittyvät kuvatiedostot
`sounds` | Sovelluksen äänitiedostot

## Moduulit

Sovellusta varten on luotu moduulit, joita käytetään sekä asiakas- että hallintasovelluksessa. Mooduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Moduulin nimi | Käyttötarkoitus |
| --- | --- |
`dbOperation.py` | Tietokantaoperaatiot: haku ,lisäys, päivitys ja poisto
`cipher.py` | Tietokantayhteyden salasanan salaus ja purkaminen 
`sound.py` | Sovelluksen äänipalautteen tuottamiseen tarvittavat metodit 

## Tarvittavat kirjastot

Sovellus käyttää PySide6:n kirjastoja käyttöliittymän toimimiseen. Tietokantaoperaatioissa käytetään Psycopg2-kirjastoa ja salauksessa cryptography-kirjastoa. Tarkemmat tiedot ilmenevät `requirements.txt` tiedostosta.

## Toimenpiteet repositorion kloonaamisen jälkeen

Kun repositorio on kloonattu tai siitä on luotu fork, tehdään ohjelmointiympäristön vaatimat asetukset. Sovellus on kirjoitettu `Python 3.12.7`-sersiolla. Sitä varten luodaan virtuaaliympäristö komenolla `python -m venv venv`. Jos koneessa on asennettuna oikea python versio, riittää, että virtuaaliympäristö aktivoidaan komenolla `./Activate.ps1` hakemistossa `venv\scripts`. Jos koneessa on usempia Python-versioita virtuaaliympäristö luodaan komenolla `py -3.12 -m venv venv`. Virtuaali ympäristön aktivoinnin jälkeen on syytä varmistaa tilariviltä, että visual Studio Code on ottanut tämän tulkin käyttöön. Jos aktivointi ei onnistu puuttuvien oikeuksien takia, suorita pääkäyttäjänä **Powershell**-komento `Set -ExecutionPolicy -ExecutionPolicy RemoteSigned`, joka mahdollistaa paikallisesti tallennettujen PowerShell-skriptien suorittamisen. 

Kun virtuaali ympäristö on luotu ja otettu käyttöön, asennetaan tarvittavat kirjastot komenolla `pip install -r requirements.txt`. Sovelluksen toiminta testataan suorittamalla `user.py`.

# Sovelluksen muuttaminen ajettavaksi tiedostoksi

Sovellus muunetaan ajettavaan muotoon **PyInstaller**-ohjelmalla. Ohjeet tehtävän suorittamiseen löytyvät hallintaohjelman repositoriosta (https://github.com/HennaSalla/Autolainaus_hallinta/wiki/Sovelluskehitt%C3%A4jille#sovelluksen-muuttaminen-ajettavaksi-tiedostoksi).

# Asennusohjelman rakentaminen

Sovelluksen asentaminen tapahtuu **NSIS**-ohjelmaa käyttäen. Repositoriossa on `template.nsi`-skripti, joka sisältää tarvittavat tiedot varsinaisen asennus skriptin rakentamiseen. Varsinaisen asennus skriptin on `user.nsi`.

Asennus skripti käänetään asennusohjelmaksi joko **NSIS**-ohjelmassa valitsemalla **Compile NSI scripts**. Sovellukselle voi myös tehdä yksinkertaisen asennuspaketin kopioimalla repositorioon `dist\user`-hakemiston sisällön ja tekemällä siitä **zip**-pakatun tiedoston käytämällä **NSIS**-ohjelman toimintoa `Installer based on .ZIP file`.

Asennus skriptiin lisätään sunktio, joka mahdollistaa ohjelman suorittamisen asennuksen päätyttyä. Ohjelma antaa koneen kaikkille käyttäjille oikeuden päivittää `currentCar.png`-tiedostoa. Oikeus tarvitaan, mikäli sovellus asennetaan suojattuun hakemistoon, kuten `programfiles`.

# Asiakkaan eirtyistoivomukset

Asiakas halusi painikkeiden ympärille viivan. Sitä ei voi suoraan määritellä Qt Designer-ohjelman asetuksisata, vaan se on käsinlisättävä `Style Sheet`-määritykseen. Jos painikeille halutaan esimekriksi valkoinen reunaviiva, se määritellään seuraavasti: `border: 5px solid rgb(255, 255, 255);`. Näillä asetuksilla reunaviivasta tulee 5 pixeliä leveä yhtenäinen viiva jonka väri on tosiaan valkoinen. Valmis `border-color` määritys ei muuta reunan väriä. 
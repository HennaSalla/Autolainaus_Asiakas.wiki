# Autolainaussovelluksen asiakaskäyttöliitymän ohjeet

Sovelluksen pääaisiallinen kyättötarkoitus on pitää listaa Rasekon autoista jotka on lainassa tai paikalla koululla. Alhaalla löytyy käyttöohjeet ohjelman jokaiselle sivulle ja selosteita joistain tärkeimistä toiminnoista.

## Aiakaskäyttöliitymän aloitus sivu

Sovelluksen aloitussivun oikeastayläkulmasta löytyy ääni nappula jota klikkaamalla saa äänet päälle ohjelmassa. Oletus asetuksena ääni on mykistettynä. Pystyt myös pitämään silmällä listoja vapaista ja lainassa olevista autoista. `Vapaana` listassa autojen tietoina ovat rekisterinumero, merkki, malli, tieto maauaali- tai automaattiviahteistosta sekä auton paikkamäärä kuskimukaan luettuna. `Ajossa` listalla auton tietoina ovat rekisterinumero, merkki, malli, tieto manuaali- tai automaatti biahteistosta, auton paikka määrä sekä kuskin nimi jolla auto on lainassa. Jos `Ajossa` lista on tyhjänä ei `Palauta auto` nappi ole aktiivisena ja jos `Vapaana` lista on tyhjä ei `Lainaa auto` nappi ole aktiivinen. Alapuolella on kuva sivusta:

![imge](https://i.imgur.com/zPxLGxd.png)

_`Lainaa auto`-nappia (1) painamalla päästään itse lainaus sivulle jossa voit ottaa itsellesi ajoon vapaana olevan auton. `Palauta auto`-nappia (2) painamalla päästään vuorostaan palauta sivulle jossa voidaan palauttaa lainassa oleva auto. `Vapaana`-lista (3) sisältää listan sillä hetkellä vapaana olevista autoista. Jos lista on tyhjänä ja kaikki autot ajossa deaktivoituu myös `Lainaa auto`-nappi koska autoja ei ole enää lainnatavaksi. `Ajossa`-lista (4) sisältää listan lainatuista autoista joista löytyy myös lainaajan nimi. Jos tämä lista on tyhjänä deaktivoituu `Palauta auto`-nappi koska autoja ei ole palautettavaksi. Sivun ylä kulmassa on ääni painike (5) jolla hallitaan sovelluksen äänitiedostoja. Jos nappia painaa tulee viereen merkki jolloin sovelluksen äänet on kytketty päälle._

## Asiakaskäyttöliitymän lainaus sivu

Kuin `Lainaa auto`-painiketta on painettu aukeaa itse lainaus sivu. Kun sivu aukeaa näet `Lainaaja` tekstin jonka alapuolella on ihmisen kuva. Tämän alapuolella on teksti kenttä jossa lukee `Lue viivakoodi`. Tähän luetaan auton ajokortista lainaajan viivakoodi. Esiin ilemstyy myös `Kumoa`-nappi. Tästä alapuolella kuva.

![imge](https://i.imgur.com/21Bb0th.png)

Jos oma henkilötunnus ei ole listastu lainaajaksi tulee esiin seuraava virheilmoitus joka pyyttää ottamaan yhteyttä henkilökuntaan:

![imge](https://i.imgur.com/zQE722V.png)

Kuin henkilötunnus on luettu se ei tule näkyviin mutta ihmisen kuvan alle tulee lainaajan nimi ja aukeaa uusi otsikko `Auto` jonka alapuolella on kuva autosta ja avaimista sekä reksiterikilvessä oleva tekstikenttä jossa lukee `Lue avain`. Tässä kohtaa luet auton avaimen perän. Ala puoellla kuva näkymästä.

![imge](https://i.imgur.com/5rCyPtj.png)

Jos autosta on jäänyt palautus tekemättä ja luetkin auton avaimet jossa on lainaus käynissä tulee vastaan seuraavan lainen virhe ilmoitus joka ilmoittaa että autoaa ei ole palautettu ja pyytää ottamaan yhteyttä henkilökuntaan:

![imge](https://i.imgur.com/wdwnkI3.png)

Kun auton avaimenperäkin onlettu tulevat esiin viellä lainatun auton kuva sekä päivämäärä ja kellon aika koska auto on lainattu. Tämän jälkeen apina `OK`-nappia ja lainaus on suoritettu. Alhaalla kuva ja vähän lisää selitystä.

![imge](https://i.imgur.com/eKnXrID.png)

_Loppu näkymässä näkyy `Lainaaja`-otsikko ja kuvake ja niiden alapuolella lainaajan nimi (1) Oma hetusi on piilotettuna. Sen vieressä näkyy `Auto`-otsikko ja kuvake sekä rekisterinumero sekä auton merkki ja malli sekä paikka määrä kuski mukaan luettuna (2). Sivussa nähdään lainatun auton kuva (3). Sivun vasemassa alakulmassa on kalenterin kuva sekä päivämäärä jona auto on otettu lainaan (4) ja sen vieressä on kello kuvake jonka alapuolella on aika jolloin otit auton lainaan (5). Jos kaikki tiedot näyttävät oikealta voit painaa `OK`-painiketta (6) suoritaaksesi lainauksen ja palataksesi alkunäkymään. Jos joku lainaus tilanteessa on mennyt vikaan tai et haluakkaan ottaa auto lainaan voit missä tahansa kohtaa lainaus tilanetta painaa `Kumoa`-painiketta (7) joka palauttaa sinut sovelluksen alkunäkymään._

## Asiakaskäyttöliittymän palautus sivu

`Palauta auto`-nappia painamalla päästään auton palautus sivulle. Alapuolella on kuva auton palautus sivusta.

![imge](https://i.imgur.com/7CK39S9.png)

_Kun auton palautus sivu avautuu näkyy siellä otsikko `Auto` sekä sama auton kuvake kuin Lainaus sivulla. Siinä on myös teksti kenttää rekisterikilvessä jossa lukee `Lue avain` (1). Tähän kuin lukee auton avaimenpreässä olevan viivakoodin on auto palautettu ja siirytään takaisin sovelluksen alkunäkymään. Sivulla on myös `Kumoa`-nappi (2) jota voit painaa siinä kohtaa jos et tahdokkaan palauttaa autoa ja jatkaa lainaustasi viellä. Tämän painaminen palauttaa sinut sovelluksen alkunäkymään_

Tälle sivulle on kerätty ohjeita Kohan ohje suomeksi -wikin muotoiluun, jotta jokainen osio on eri tekijästä riippumatta mahdollisimman samanlainen, esim. asioihin/toimintoihin/nappuloihin viitataan aina samalla tavalla ja korostukset tehdään samalla tavalla. 

## Yleisiä ohjeita

* Viittaa osioon/toimintoon/nappiin aina _kursiivilla_.
  * Jos Kohan toimintonapissa on kuvakkeita (viivoja/plussia), älä kirjoita niitä tekstiin.
* Korosta **boldauksella** tärkeää asiaa tai huomiota. Älä käytä liikaa, jotta boldaus ei menetä tarkoitustaan.
* Älä käytä hipsuja (") muuten kuin jos kirjoitat lainauksen kuvassa olevasta tekstistä (pop-upeissa ja siihen rinnastettavissa olevissa huomautuksissa). Esim. “Asiakas on jo olemassa! Paina OK siirtyäksesi tietoihin.” 
* Pyri käyttämään teksteissä aktiivimuotoja, mutta passiiviakin voi käyttää, jos se sopii asiayhteyteen paremmin.
* Kuvaa toiminto aina suoraan wikiin, ei erilliseen pdf-tiedostoon. Käyttäjät voivat halutessaan tulostaa sivun paperille tai pdf:ksi. Tämä helpottaa tiedon löytämistä.
* Jos esim. kuvassa on useita asioita, joista kerrotaan kuvan alla, laita yksittäiset kuvaukset listana pallolla.
* Jos tiedät, että toimintojen päälläolossa voi olla kimppakohtaisia eroja, vähintään huomauta, ettei se välttämättä ole kaikilla käytössä.
  * Jos mahdollista, tee selitys kummastakin vaihtoehdosta (eli miten toimii, jos on päällä ja ei ole päällä).

## Kuvat

* Käytä kuvassa asioiden ympyröimiseen punaista laatikkoa. 
  * Älä ympyröi kaikkea mahdollista tekstissä mainittua vaan tee ympyröinti vain silloin, jos tarvitsee isommasta kuvasta hoksauttaa, missä päin kuvaa se toiminto on.
* Piilota kuvista  arkaluontoinen tieto kokonaan (kuten asiakkaan tiedot tai käyttäjätunnukset) ja sellaiset tiedot, jotka on yhdistettävissä asiakkaaseen.
  * Tee piilotus harmaalla neliskanttisella laatikolla.
* Jos kuvassa on monia kohtia, joita selitetään, laita kuva ennen selityksiä. Muuten teksti ennen kuvaa.
* Pyri rajaamaan kuva sopivan pieneksi, koska isot kuvat menevät kolmipalstaisella sivulla todella pieneksi. Voit kuvaa kaapatessa muuttaa selainikkunan kokoa pienemmäksi, jolloin tiedot asettuvat selaimeen tiiviimmin.

### Kuvakoon säätö ja title/alt-teksti (saavutettavuus):

Alla on esimerkki, miten kuvan kokoa voi säätää ja miten sille saa laitettua title/alt-tekstin.

`<img src="/assets/files/docs/Tyokalut/uutisen_poisto.png" title="Uutiset-sivulta kuvakaappaus, jossa on ympyröitynä punaisella laatikolla Poista-nappula" alt="Uutiset-sivulta kuvakaappaus, jossa on ympyröitynä punaisella laatikolla Poista-nappula" style="width:90.0%" />`

Alt-tekstiin voi kirjoittaa sellaisen tiedon, mitä ei tule esille jo sitä edeltävästä tai jälkeen tulevasta tekstistä.

### Kuvankäsittelyohjelmia

Ohjelmia, joilla saa tehtyä kuvakaappauksen ja punaisen laatikon:
Screenshot Captor

Ohjelmia, jotka vaativat kaveriksi kuvakaappausohjelman tai Firefoxin kuvakaappaus-toiminnon (hiiren oikean näppäimen takana):
Irfanview, Paint

## Otsikot
* Tee otsikkotasoja runsaasti, ne helpottaa tietojen löytämistä.
* Laita numerointi aina kaikille otsikkotasoille.


## Huomautukselle laatikko

Jos haluat jonkin huomautuksen tai vinkin värillisellä taustalla olevaan laatikkoon, lisää kappaleen loppuun seuraavalle riville {: .notice--warning}.

![kuva](https://user-images.githubusercontent.com/33121325/217807624-0285e649-ad6d-49db-86da-9c533bad0a06.png)

```
**Huom!** Vanhentuneet uutiset poistuvat käyttäjien näkyviltä
vanhentumispäivänä, mutta eivät poistu automaattisesti uutislistasta. Ne
pitää halutessaan poistaa manuaalisesti.
{: .notice--warning}
```
## Ohjeen muokkaaminen

Kohan ohje suomeksi -ohjeen muokkaaminen onnistuu Koha-Suomen GitHubissa [kohasuomi.github.io](https://github.com/KohaSuomi/kohasuomi.github.io)-tietovarannossa.

Ohjeen tekstit löytyvät _docs-kansiosta ja kuvat assets-kansiosta.

![kuva](https://github.com/user-attachments/assets/0e5b6262-e252-43cf-aae4-085f23786f3d)

Jokaisella ohjeen osiolla on oma md-päätteinen eli markdown-muotoinen tiedostonsa. Vasemmassa reunassa on navigaatio, jonka saa Files-sanan viereisestä kuvakkeesta tarvittaessa piiloon. Tällöin näkyville jää vain oikeanpuoleinen osio.

![kuva](https://github.com/user-attachments/assets/b219a570-e8c1-43ce-921b-2f605724a1eb)

Valitse sopiva tiedosto ja klikkaa se auki, jolloin näkyville tulee kyseisen sivun tiedot/esikatselu. Voit muokata tietoja klikkaamalla oikealla ylhäällä olevaa kynä-kuvaketta.

![kuva](https://github.com/user-attachments/assets/ff498d02-3fee-412e-98ba-70372c934eb6)

Tekstit avautuvat näkyville ”plain textinä”, jota voit muokata. Erilaiset muotoilut tehdään markdown-määrityksillä. [Markdownin perusteet](https://www.markdownguide.org/basic-syntax/).

Kuvat viedään assets-kansioon (ohje jäljempänä) ja tekstissä niihin viitataan tiedostopolulla. Hyödynnä jo olemassa olevia linkkejä kopioimalla ja muokkaamalla niitä. Vain tiedoston nimi muuttuu.


![kuva](https://github.com/user-attachments/assets/17f694f6-7ada-475f-900c-cd7d8fe60e17)

Kun olet tehnyt tarvittavat muutokset, valitse oikealta ylhäältä _Commit changes..._ -nappi. Siitä avautuu popup-ikkuna, jossa kirjoita ylempään _Commit message_ -kenttään lyhyt kuvaus tekemästäsi muutoksesta. Voit kirjoittaa myös _Add an optional…_ -kenttään halutessasi vähän pidemmästi, mitä muutoksia teit. Varmista, että valinta on _Commit directly to the master branch_ -kohdassa ja klikkaa sitten _Commit changes_ -nappia.

![kuva](https://github.com/user-attachments/assets/53227f2d-4743-4eda-9ba5-610d2b21ca81)

Palaat sen jälkeen tiedoston esikatseluun.

Kun tiedosto tallennetaan, menee hetki, että muuttuneet tiedot tulevat näkyviin Koha-Suomen verkkosivuille. Taustalla on Jenkins-palvelu, joka pyörättää sivut julki omalla tahdillaan.

## Kuvan lisääminen assets-kansioon

Mene assets-kansioon ja siellä files -> docs -> soveltuvan osa-alueen kansio ja valitse sitten oikealta ylhäältä ”Add file” -> Upload files.

![kuva](https://github.com/user-attachments/assets/a119adac-6f1e-4059-9f3b-4713a1a07b94)

Avautuu sivu, jossa voit joko raahata haluamasi tiedostot tiedostoalueelle tai avata tiedostojen valinnan _choose your files_ -kohdasta.

![kuva](https://github.com/user-attachments/assets/8eef56ab-05fb-4419-9dc0-36f77f187936)

Kirjoita _Commit changes_ -osiossa ylempään kenttään lyhyt kuvaus tekemästäsi muutoksesta (esim. Asiakkaat osion kuvia) ja alempaan halutessasi vähän pidempi kuvaus. Varmista, että valinta on _Commit directly to the master branch_ -kohdassa ja klikkaa sitten _Commit changes_ -nappia.

Palaat sen jälkeen tiedostonäkymään. Kun tiedosto tallennetaan, menee hetki, että muuttuneet tiedot tulevat näkyviin Koha-Suomen verkkosivuille. Taustalla on Jenkins-palvelu, joka pyörättää sivut julki omalla tahdillaan.

## Olemassa olevan kuvan vaihtaminen

Joskus on tarpeen vaihtaa olemassa oleva kuva toiseen. Se onnistuu helpoiten siten, että tee uusi kuva samalla nimellä kuin aikaisempi oli ja vie uusi samanniminen kuva GitHubiin [Kuvan lisääminen assets-kansioon](https://github.com/KohaSuomi/kohasuomi.github.io/wiki/Kohan-ohje-suomeksi-%E2%80%90ohjeen-muokkaaminen#kuvan-lis%C3%A4%C3%A4minen-assets-kansioon) -ohjeen mukaisesti. Vanha kuva korvautuu uudella ja tulee näkyviin ohjeisiin Jenkinsin pyörähdettyä.

Näin ei tarvitse tehdä muutoksia itse ohjetekstiin ja tiedostolinkkeihin.


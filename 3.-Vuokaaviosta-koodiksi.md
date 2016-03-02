### Esimerkkejä vuokaavion laatimisesta ja sen muuttamisesta koodiksi:

1. Liiketunnistin joka nukkuu virransäästötilassa ja sytyttää valon jos näkee liikettä, sammuttaa sen jos liikettä ei näy.
![vuokaavio_1](https://cloud.githubusercontent.com/assets/4332087/7020157/68b89624-dd1f-11e4-95d3-7522668f722b.jpg)


2. Liiketunnistin joka nukkuu kunnes on tarpeeksi pimeää. Alkaa sen jälkeen tarkkailemaan näkyykö liikettä ja ohjaamaan valoa sen mukaan. Jos valoa on tarpeeksi palaa odottamaan pimeää. Huomatkaa että koska arduino voi nukkua pisimmillään vain 8s niin while silmukkaa on käytetty tekemään pidempi unijakso.


![vuokaavio_2](https://cloud.githubusercontent.com/assets/4332087/7020185/92770dd8-dd1f-11e4-96c6-3544b6d4d0b2.jpg)



***

### Virransäästö:

Koodeissa käytetään helppokäyttöistä arduinon "low power" -kirjastoa. Suosittelen sitä patterikäyttöisten laitteiden tekijöille.

https://github.com/rocketscream/Low-Power


***




3. Kastelu ja lannoitusjärjestelmä joka ruiskuttaa vettä lämpötilan ja maankosteuden mukaan. Näistä riippumatta ruiskuttaa lannoitetta  kellomoduulin avulla asetettujen hälytysten ajastamana. Ohjelma siis menee eri osioihin sen mukaan onko eri ehtojen "liput" merkitty tosiksi vai ei. Nämä muuttujat pitää muistaa nollata jossakin kohdissa koodia etteivät ne jää vahingossa päälle.

![vuokaavio_3](https://cloud.githubusercontent.com/assets/4332087/7020678/b817c8d0-dd23-11e4-9f07-3d3ca74b96a6.jpg)
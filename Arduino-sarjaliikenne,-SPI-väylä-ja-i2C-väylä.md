### Sarjaliikenne

Käyettäessä sarjaliikenneyhteyttä esimerkiksi tietokoneen ja Arduinon välillä, molempien laitteiden kellopulssien pitää olla samalla taajuudella. Sarjaliikenneväylän avulla voidaan yhdistää toisiinsa ainoastaan kaksi laitetta samanaikaisesti.

![Sarjaliikenne](https://cdn.sparkfun.com/assets/5/c/a/3/0/51adfda8ce395f935d000000.png)

### SPI-väylä

SPI-väylän avulla voidaan liittää yhteen "master" laitteeseen useita "slave" laitteita. Yhden master laitteen ja slave laitteen liittäminen toisiinsa vaatii neljä linjaa laitteiden väliseen kommunikointiin. Jokainen järjestelmään liitetty uusi slave laite vaatii oman i/o pinnin master laitteesta. Mikäli arduinoon haluttaisiin liittää useita lisälaitteita tai sensoreita, jotka käyttävät SPI-linjaa, tulee johdinjärjestelyistä helposti hyvin monimutkaisia.

![SPI väylän rakenne](https://cdn.sparkfun.com/assets/e/b/d/5/8/51adfda8ce395f9d5d000000.png)

### i2C = Inter-Integrated Circuit (pronounced I squared C)  

I2C on dataprotokolla, jota voidaan hyödyntää erilaisten sulautettujen järjestelmien osien välisessä kommunikoinnissa. Se mahdollistaa useiden "slave" laitteiden tai piirien kommunikaation yhden tai useamman "master" piirin tai mikrokontrollerin kanssa. i2C bus tai i2C väylä tarvitsee ainoastaan kaksi signaalijohdinta kommunikointiin:

![i2C](https://cdn.sparkfun.com/assets/3/d/1/b/6/51adfda8ce395f151b000000.png)

Kussakin i2C väylässä tarvitaan SCL eli kellopulssisignaali ja SDA eli datasidnaali. Signaalijohtimissa tarvitaan ns. ylösvetovastus. Joissakin Arduino yhteensopisvissa i2c laitteissa nämä ylösvetovastukset on sisäänrakennettu boardiin tai mooduuliin (esim. LCD näytöt).

![12C rakenne ja ylösvetovastukset](https://cdn.sparkfun.com/assets/5/f/5/a/1/51adff65ce395ff71a000000.png)

i2c moduulilla varsutetut LCD-näytöt kytketään Arduinoon seuraavalla tavalla (huom! ylösvetovastukset koulun näytöissä valmiina moduuleissa)

![LCDi2c](http://farm3.staticflickr.com/2874/10265116535_b59d85a5bd_o.png)

![LCDi2c](http://farm3.staticflickr.com/2874/10265116535_b59d85a5bd_o.png)
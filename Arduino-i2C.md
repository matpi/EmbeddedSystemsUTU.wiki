### i2C = Inter-Integrated Circuit (pronounced I squared C)  

I2C on dataprotokolla, jota voidaan hyödyntää erilaisten sulautettujen järjestelmien osien välisessä kommunikoinnissa. Se mahdollistaa useiden "slave" laitteiden tai piirien kommunikaation yhden tai useamman "master" piirin tai mikrokontrollerin kanssa. i2C bus tai i2C väylä tarvitsee ainoastaan kaksi signaalijohdinta kommunikointiin:

![i2C](https://cdn.sparkfun.com/assets/3/d/1/b/6/51adfda8ce395f151b000000.png)

Kussakin i2C väylässä tarvitaan SCL eli kellopulssisignaali ja SDA eli datasidnaali. Signaalijohtimissa tarvitaan ns. ylösvetovastus. Joissakin Arduino yhteensopisvissa i2c laitteissa nämä ylösvetovastukset on sisäänrakennettu boardiin tai mooduuliin (esim. LCD näytöt).

![12C rakenne ja ylösvetovastukset](https://cdn.sparkfun.com/assets/5/f/5/a/1/51adff65ce395ff71a000000.png)
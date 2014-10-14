RGB-ledit ovat moniväriledejä (R=red, G=green, B=blue), joissa on tyypillisesti neljä jalkaa. RGB-ledit voivat olla joko yhteisanodi- tai yhteiskatodikytkettyjä. Ledin yhteinen anodi/katodi -jalka on yleensä muita ledin jalkoja pidempi. Yhteisanodikytketty RGB-led kytketään virtapiiriin niin, että yhteiseen anodi-jalkaan tuodaan ledille sopiva jännite, ja kolme muuta ledin jalkaa kytketään kukin oman sarjavastuksen kautta virtalähteen miinukselle.  

![RGB](https://c2.staticflickr.com/6/5602/15518281815_722ddc5993_m.jpg)

Arduino-ohjattuna yhteisanodi-RGB led toimii siten, että ledin anodi kytketään +5V jännitteeseen, ja muut ledin jalat kukin omaan output pinniinsä vastuksen kautta. Led syttyy, kun output asetetaan nollatilaan. Kun digitaalinen output on nollatilassa, se ikään kuin imee virtaa, joka tulee +5V:sta ledin kautta pinnille. Näin RGB-led on osa suljettua virtapiiriä. Ledin väriä voidaan vaihtaa siten, että halutulla tavalla kytketään yksi kerrallaan kukin kolmesta lediin yhdistetystä output pinnistä nollaksi.

Tee seuraava kytkentä. Tarvitset Arduino Uno tai Arduino Nano boardin, 1 kpl RGB-ledin (yhteisanodikytkentä), sekä 3 kpl 220 ohmin vastuksia.

![RGB_00](http://farm4.staticflickr.com/3956/15350648679_d155b423e6_b.jpg)

Seuraavassa kytkennässä on Arduino Uno tai Nano boardin, RGB-ledin ja 220 ohmin vastusten lisäksi 3 kpl painokytkimiä (S1 - S3) sekä 3 kpl 1 kilo-ohmin vastuksia (R1 - R3) 

![RGB_kytk](http://farm3.staticflickr.com/2945/15332100260_5797bdc60f_b.jpg)

Kopioi seuraava koodi Arduino-ohjelmaan:

<pre>
<span style="color: #CC6600;">int</span> led=13;

<span style="color: #CC6600;">int</span> led2=12;

<span style="color: #CC6600;">int</span> led3=11;

<span style="color: #CC6600;">int</span> p1=8;

<span style="color: #CC6600;">int</span> p2=7;

<span style="color: #CC6600;">int</span> p3=4;

<span style="color: #CC6600;">void</span> <span style="color: #CC6600;"><b>setup</b></span>()

{

<span style="color: #CC6600;">pinMode</span>(led,<span style="color: #006699;">OUTPUT</span>);

<span style="color: #CC6600;">pinMode</span>(led2,<span style="color: #006699;">OUTPUT</span>);

<span style="color: #CC6600;">pinMode</span>(led3,<span style="color: #006699;">OUTPUT</span>);

<span style="color: #CC6600;">pinMode</span>(p1,<span style="color: #006699;">INPUT</span>);

<span style="color: #CC6600;">pinMode</span>(p2,<span style="color: #006699;">INPUT</span>);

<span style="color: #CC6600;">pinMode</span>(p3,<span style="color: #006699;">INPUT</span>);

}

<span style="color: #CC6600;">void</span> <span style="color: #CC6600;"><b>loop</b></span>()

{

<span style="color: #CC6600;">if</span> (<span style="color: #CC6600;">digitalRead</span>(p1) == <span style="color: #006699;">HIGH</span>)

{

<span style="color: #CC6600;">digitalWrite</span>(led,<span style="color: #006699;">LOW</span>);

<span style="color: #CC6600;">delay</span>(1000);

}

<span style="color: #CC6600;">else</span>

{

<span style="color: #CC6600;">delay</span>(5);

<span style="color: #CC6600;">digitalWrite</span>(led,<span style="color: #006699;">HIGH</span>);

<span style="color: #CC6600;">digitalWrite</span>(led2,<span style="color: #006699;">HIGH</span>);

<span style="color: #CC6600;">digitalWrite</span>(led3,<span style="color: #006699;">HIGH</span>);

}

<span style="color: #CC6600;">if</span> (<span style="color: #CC6600;">digitalRead</span>(p2) == <span style="color: #006699;">HIGH</span>)

{&nbsp;

<span style="color: #CC6600;">digitalWrite</span>(led2,<span style="color: #006699;">LOW</span>);

<span style="color: #CC6600;">delay</span>(1000);

}

<span style="color: #CC6600;">else</span>

{

<span style="color: #CC6600;">delay</span>(5);

<span style="color: #CC6600;">digitalWrite</span>(led,<span style="color: #006699;">HIGH</span>);

<span style="color: #CC6600;">digitalWrite</span>(led2,<span style="color: #006699;">HIGH</span>);

<span style="color: #CC6600;">digitalWrite</span>(led3,<span style="color: #006699;">HIGH</span>);

}

<span style="color: #CC6600;">if</span> (<span style="color: #CC6600;">digitalRead</span>(p3) == <span style="color: #006699;">HIGH</span>)

{

<span style="color: #CC6600;">digitalWrite</span>(led3,<span style="color: #006699;">LOW</span>);

<span style="color: #CC6600;">delay</span>(1000);

}

<span style="color: #CC6600;">else</span>

{

<span style="color: #CC6600;">delay</span>(5);

<span style="color: #CC6600;">digitalWrite</span>(led,<span style="color: #006699;">HIGH</span>);

<span style="color: #CC6600;">digitalWrite</span>(led2,<span style="color: #006699;">HIGH</span>);

<span style="color: #CC6600;">digitalWrite</span>(led3,<span style="color: #006699;">HIGH</span>);

}

}

</pre>
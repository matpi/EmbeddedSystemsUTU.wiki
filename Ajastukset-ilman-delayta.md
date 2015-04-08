1. Tässä on koodi joka välkyttää lediä ilman delayta:


2. Tässä on koodi joka laskee napinpainalluksia 3s ajan, max 5 painallusta. Se myös tunnistaa tilanteen jos nappia pidetään pohjassa eikä laske sitä moneksi painallukseksi.

[quote]
[color=#CC6600]const[/color] [color=#CC6600]int[/color] nappiPinni =  2;     


[color=#CC6600]unsigned[/color] [color=#CC6600]long[/color] napinTilat[] = {1,1,1,1,1};             [color=#7E7E7E]// lukutaulukko viidelle arvolle[/color]
[color=#CC6600]unsigned[/color] [color=#CC6600]long[/color] alkuAika = 0;        [color=#7E7E7E]// aluksi nollassa[/color]
[color=#CC6600]unsigned[/color] [color=#CC6600]long[/color] nykyAika = 0;        [color=#7E7E7E]// [/color]

[color=#CC6600]void[/color] [color=#CC6600][b]setup[/b][/color]() {
  [color=#CC6600][b]Serial[/b][/color].[color=#CC6600]begin[/color](9600);

  [color=#CC6600]pinMode[/color](nappiPinni, [color=#006699]INPUT_PULLUP[/color]);      
}

[color=#CC6600]void[/color] [color=#CC6600][b]loop[/b][/color]()
{
  
  
  [color=#7E7E7E]// jos saadaan painallus[/color]
  [color=#CC6600]if[/color]([color=#CC6600]digitalRead[/color](nappiPinni) != 1)
  {
[color=#7E7E7E]// tarkkaillaan napinpainalluksia 2s ja tallennetaan niiden ajat[/color]
  alkuAika = [color=#CC6600]millis[/color]();
  nykyAika = [color=#CC6600]millis[/color]();
  [color=#CC6600]int[/color] i = 0;
 
 [color=#7E7E7E]// toistetaan kunnes 2s on kulunut tai viides painallus tallennettu[/color]
  [color=#CC6600]while[/color](nykyAika - alkuAika < 3000 && napinTilat[4] == 1)
  {
   
    nykyAika = [color=#CC6600]millis[/color](); [color=#7E7E7E]//tämä kasvaa kerta kerralta[/color]
    napinTilat[i] = [color=#CC6600]digitalRead[/color](nappiPinni);
  [color=#CC6600]if[/color](napinTilat[i] != 1 ) 
  {
  
   
    napinTilat[i] = nykyAika - alkuAika; [color=#7E7E7E]// tallennetaan lukujonon paikkaan napin painon aika[/color]
    [color=#CC6600]delay[/color](200); [color=#7E7E7E]// odotetaan että kytkin lakkaa värähtelemästä tätä voi lyhentää jos haluaa nopeita painalluksia[/color]
     [color=#7E7E7E]//odotetaan että kytkin menee pois päältä välillä[/color]
     [color=#CC6600]while[/color]([color=#CC6600]digitalRead[/color](nappiPinni) == 0)
     {
       [color=#7E7E7E]//ei tehdä mitään vaan tästä silmukasta poistutaan jos nappia ei enää paineta[/color]
     }
    i++; [color=#7E7E7E]//vaihdetaan tallennuspaikka seuraavaan jos nappi on painettu[/color]
  }
  
  }
  
  
  
[color=#CC6600][b]Serial[/b][/color].[color=#CC6600]println[/color]([color=#006699]"X"[/color]);
[color=#CC6600]delay[/color](100);

  
  [color=#CC6600]if[/color](napinTilat[0] != 1)
  {
   [color=#CC6600]for[/color]([color=#CC6600]int[/color] i = 0; i <5; i++)
  {
    [color=#CC6600][b]Serial[/b][/color].[color=#CC6600]println[/color](napinTilat[i]);
   
  }
  }

  [color=#CC6600]for[/color]([color=#CC6600]int[/color] i = 0; i <5; i++)
  {
    
    napinTilat[i] = 1; [color=#7E7E7E]// ja nollaataan samalla jokainen paikka.[/color]
  }
  }
}


[/quote]


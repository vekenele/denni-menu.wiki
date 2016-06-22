Administrátor má možnost nahrát týdenní menu pomocí textového souboru ve speciálním formátu. Příklad tohoto souboru je zobrazen níže. Po něm následuje popis onoho souboru. 

    *Monday;2016-03-10*
    [appetizer]Chléb s máslem;1,2,3;10;20*Bageta se šunkou;4;10;20[/appetizer]

    [soup]Česnečka;2,5;12;25*Hrachová;1;10;25[/soup]

    [dessert]Koláč;3;20;25*Vánočka;1,2;5;10[/dessert]

    [mainDish]Svíčková;1;50;60*Vepřový řízek;3,4;30;90[/mainDish]

    ---------------------------------------------------

    *Tuesday;2016-03-11*
    [appetizer]Obložený talíř;1;10;20*Tlačenka;1;10;20[/appetizer]

    [soup]Gulášová;2,3,5;7;25*Rajská;1;12;25[/soup]

    [dessert]Domácí buchty;3;12;25*Zmrzlina;1,2;7;10[/dessert]

    [mainDish]Smažený sýr;1,7;42;60*Bramboráky;2;20;90[/mainDish]

    ---------------------------------------------------

    *Wednesday;2016-03-12*
    [appetizer]Tyčinky;1;10;20*Sýr;1,2;10;20[/appetizer]

    [soup]Zelová;2,3,5;10;25*Frankfurtská;1;11;25[/soup]

    [dessert]Sladké nudle;3;18;25*Oplatek;1,2;4;10[/dessert]

    [mainDish]Smažený hermelín;1,7;50;60*Kuřecí řízek;2;35;90[/mainDish]

    ---------------------------------------------------

    *Thursday;2016-03-13*
    [appetizer]Mořské plody;1;17;20*Okurka;1,2;4;20[/appetizer]

    [soup]Bramborová;2,5;8;25*Mléčná;1;15;25[/soup]

    [dessert]Medovník;3;15;25*Řez;1,2;6;10[/dessert]

    [mainDish]Rizoto;1,7;30;60*Hovězí steak;2,4;50;90[/mainDish]

    ---------------------------------------------------

    *Friday;2016-03-14*
    [appetizer]Vafle;1,2;10;20*Kompot;1,2;11;20*Obložený talíř;1;10;20[/appetizer]

    [soup]Rajská;1;12;25*Krémová;1,2,3;18;25*Houbová;1,2;12;25[/soup]

    [dessert]Medovník;3;15;25*Řez;1,2;6;10*Palačinky;2,4,5;20;40[/dessert]

    [mainDish]Žemlovka;1,7;25;60*Hovězí steak;2,4;50;90*Knedlo, vepřo, zelo;1;50;120[/mainDish]

    ---------------------------------------------------

Soubor se skládá z pěti bloků, které reprezentují menu pro každý pracovní den v týdnu. Každý blok začíná uvedením dne a data tohoto dne. Tento údaj je ohraničen hvězdičkami a den od data je oddělen středníkem. Datum je uvedené ve formátu `YYYY-MM-DD`.

Na dalším řádku se zapisuje nabídka předkrmů. Řádek musí začínat značkou `[appetizer]` a končit značkou `[/appetizer]`. Mezi tyto značky se zapisuje nabídka předkrmů pro daný den. Formát je následující: `Název první varianty;alergeny oddělené čárkou;náklady;prodejní cena*Název druhé varianty...`. Je tedy zřejmé, že jednotlivé varianty předkrmů jsou od sebe oddělené * (hvězdičkou).

Na další řádky se zapisují obdobně ostatní prvky menu. Postupně je to nabídka polévek, dezertů a hlavních jídel. Formát zápisu je obdobný zápisu předkrmu. Zápis se liší pouze úvodními značkami, jejichž názvy odpovídají uváděnému prvku menu. 

Důležité je, aby bloky, reprezentující menu pro daný den, byly odděleny pomocí řádku s pomlčkami. 
Při tvorbě menu doporučujeme vycházet z výše uvedeného vzorového menu.
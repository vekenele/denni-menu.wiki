# Návrh webové aplikace restaurace VEKENELE

* **Role návštěvníka**
    * Po přístupu do aplikace návštěvníka přivítá úvodní stránka restaurace VEKENELE.
    * Může si zobrazit různé informace, od kontaktu, přes stálou nábídku restaurace až po denní menu.
    * Přesune-li se návštěvník do části s denním menu, zobrazí se mu seznam jídel rozdělený do jednotlivých dnů (vždy na aktuální a následující týden) podle jednotlivých typů (předkrm, polévka, hlavní chod, dezert). U každého pokrmu je uvedena prodejní cena + možnost předobjednávky tlačítkem "to si dám".
    * U předobjednávky jídla je návštěvník povinen zadat své jméno a telefonní číslo.
    * Kompletní týdenní menu si může také stáhnout a vytisknout.
* **Role administrátora**
    * Má možnost nahrát textový [soubor předepsaného formátu](https://github.com/vekenele/denni-menu/wiki/Import-menu), který bude importovat data do XML souboru denního menu (musí být validní proti XML Schema).
    * Menu lze přidat z administrace také prostřednictvím formuláře. Může jej rovněž upravovat nebo kompletně smazat.
    * Má přístup do sekce předobjednávek, kde u daných jídel vidí seznamy zákazníků, kteří o pokrm mají zájem. Tento výstup si může pro své potřeby vytisknout.
    * U jídel uchováváme i cenu nákladů, administrátor má přístup do sekce statistik oblíbenosti a ziskovosti jídel (grafy i hodnoty).

## Ukládání dat
Budeme udržovány jediný typ XML souboru. V prvním typu bude denní menu na celý týden, v druhém typu XML souborů budeme uchovávat zákazníky, kteří si předobjednali některé jídlo.

### XML pro denní menu
Soubor by mohl vypadat následovně:

    <?xml version="1.0" encoding="UTF-8" ?>
    <dailymenu>
        <validFrom>2016-05-20</validFrom>
        <validTo>2016-05-24</validTo>
        <monday date="2016-05-20>
            <appetizer>
                <name>Chléb se sádlem a pažitkou</name>
                <allergens>1,3</allergens>
                <costPrice>5</costPrice>
                <sellPrice>12</sellPrice>
                <preorders>
                    <customer cid="1"/>
                    <customer cid="3"/>
                </preorders>
            </appetizer>
            <soup>
                <name>Kulajda</name>
                <allergens>2,5</allergens>
                <costPrice>12</costPrice>
                <sellPrice>25</sellPrice>
                <preorders>
                    <customer cid="2"/>
                    <customer cid="5"/>
                </preorders>
            </soup>
            <mainDish>
                <variant>
                    <name>Svíčková</name>
                    <allergens>1,6</allergens>
                    <costPrice>45</costPrice>
                    <sellPrice>89</sellPrice>
                    <preorders>
                        <customer cid="1"/>
                        <customer cid="2"/>
                    </preorders>
                </variant>
                <variant>
                    <name>Salát s lososem</name>
                    <allergens>3,4</allergens>
                    <costPrice>42</costPrice>
                    <sellPrice>85</sellPrice>
                    <preorders>
                        <customer cid="3"/>
                        <customer cid="4"/>
                        <customer cid="5"/>
                    </preorders>
                </variant>
            </mainDish>
            <dessert>
                <name>Jablečný závin</name>
                <allergens>3</allergens>
                <costPrice>14</costPrice>
                <sellPrice>22</sellPrice>
                <preorders>
                    <customer cid="3"/>
                    <customer cid="4"/>
                </preorders>
            </dessert>
        </monday>
        <tuesday>
            ...
        </tuesday>
        ...
    </dailymenu>

### XML pro zákazníky
Zákazníky si budeme uchovávat ve svém vlastním XML. Kdybychom chtěli v budoucnu aplikaci rozšířit o možnost registrace, nemůžeme si dovolit ukládat zákazníky do stejného soubor jako denní menu.

    <customers>
        <customer cid="1">
            <name>John Doe</name>
            <phone>+420 604 133 455</phone>
        </customer>
        <customer cid="2">
            <name>Mike Vazowski</name>
            <phone>+420 608 135 456</phone>
        </customer>
        ...                
    </customers>

## Implementace
Aplikaci naimplementujeme pomocí frameworku [Spark](http://sparkjava.com/). Na frontendovou část využijeme knihovny [jQuery](https://jquery.com/) a [Bootstrap](http://getbootstrap.com/). 
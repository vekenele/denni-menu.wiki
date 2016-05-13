# Návrh aplikace

* **Role návštěvníka**
    * Po přístupu do aplikace se návštěvníkovi zobrazí seznam restaurací, které lze filtrovat dle názvu či města.
    * Kliknutím na vybranou restauraci se rozbalí bližší údaje o restaraci společně s odkazy pro zobrazení menu na aktuální či následující týden. Místo odkazu se může objevit informace o nedostupnosti menu v případě, že ještě nebylo do aplikace zadáno.
    * Přesune-li se návštěvník na některé menu, zobrazí se mu seznam jídel rozdělený do jednotlivých dnů a dále podle jednotlivých typů (předkrm, polévka, hlavní chod, dezert). U každého chodu je uvedena prodejní cena + možnost “předobjednávky” tlačítkem “to si dám”. Neukládají se žádné informace o zákaznících, tudíž je tato funkcionalita čistě informační a zobrazuje potencionální zájem o daný pokrm.
    * Kompletní menu si může prostřednictvím tlačítka jednoduše vytisknout.
* **Role administrátora**
    * Má možnost nahrát textový soubor předepsaného formátu, který bude importovat data do XML souborů (musí být validní proti XML Schema).
    * Prostřednictvím formulářů v GUI lze přidat jednotlivé restaurace a jejich menu.
    * Může si prohlížet/tisknout menu jednotlivých restaurací.
    * Po přístupu na stránku konkrétní restaurace se zobrazují statistiky oblíbenosti (“předobjednávek”) daných jídel (graf zájmu o různé druhy jídel v již proběhlých dnech).

## Ukládání dat
Budou udržovány 2 typy XML souborů. V prvním bude seznam všech restaurací (identifikovatelné skrze id) v aplikaci společně s jejich bližšími údaji. V druhém typu XML souboru budou menu na daný týden od všech restaurací. Každý týden bude ukládán do vlastního souboru. 

### XML pro restaurace
XML pro restaurace bude uchovávat název, adresu, město, PSČ, telefon, email a případně webové stránky. Vypadat by mohl zhruba následovně:

    <?xml version="1.0" encoding="UTF-8" ?>
    <restaurants>
        <restaurant rid="1">
            <name>U Drápala</name>
            <address>Jesenická 56</address>
            <city>Olomouc</city>
            <zip>765 55</zip>
            <phone>+420 584 433 073</phone>
            <email>udrapala@seznam.cz</email>
            <www>http://www.udrapala.cz</www>
        </restaurant>
        <restaurant rid="2">
            <name>Gemer</name>
            <address>Lipovská 46</address>
            <city>Jeseník</city>
            <zip>765 89</zip>
            <phone>+420 584 454 073</phone>
            <email>restaurace@gemer.cz</email>
            <www>http://www.gemer.cz</www>
        </restaurant>
    </restaurants>

### XML pro menu restaurací
Jak již bylo zmíněno, v jednom xml souboru budeme uchovávat týdenní menu všech restaurací v aplikaci (pokud jej budou mít daný týden zadáno). Soubor by mohl vypadat následovně:

    <?xml version="1.0" encoding="UTF-8" ?>
    <dailymenu>
        <validFrom>2016-05-20</validFrom>
        <validTo>2016-05-24</validTo>
        <restaurants>
            <restaurant rid="1">
                <monday>
                    <appetizer>
                        <name>Chléb se sádlem a pažitkou</name>
                        <allergens>1,3</allergens>
                        <costPrice>5</costPrice>
                        <sellPrice>12</sellPrice>
                        <interest>0</interest>
                    </appetizer>
                    <soup>
                        <name>Kulajda</name>
                        <allergens>2,5</allergens>
                        <costPrice>12</costPrice>
                        <sellPrice>25</sellPrice>
                        <interest>6</interest>
                    </soup>
                    <mainDish>
                        <variant>
                            <name>Svíčková</name>
                            <allergens>1,6</allergens>
                            <costPrice>45</costPrice>
                            <sellPrice>89</sellPrice>
                            <interest>17</interest>
                        </variant>
                        <variant>
                            <name>Salát s lososem</name>
                            <allergens>3,4</allergens>
                            <costPrice>42</costPrice>
                            <sellPrice>85</sellPrice>
                            <interest>12</interest>
                        </variant>
                    </mainDish>
                    <dessert>
                        <name>Jablečný závin</name>
                        <allergens>3</allergens>
                        <costPrice>14</costPrice>
                        <sellPrice>22</sellPrice>
                        <interest>19</interest>
                    </dessert>
                </monday>
                <tuesday>
                    ...
                </tuesday>
                ...
            </restaurant>
            <restaurant rid="2">
                ...
            </restaurant>
        </restaurants>
    </dailymenu>

## Implementace
Aplikaci naimplementujeme pomocí frameworku [Spark](http://sparkjava.com/). Na frontendovou část využijeme knihovny [jQuery](https://jquery.com/) a [Bootstrap](http://getbootstrap.com/). 
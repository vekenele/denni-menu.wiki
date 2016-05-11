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
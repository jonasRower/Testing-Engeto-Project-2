## Porovnání výsledků POST - postup.

Budeme provádět 3 druhy testů:

1. Porovnání exportovaných dat z DB před testem a po testu.
2. Porovnání, které requesty proběhy a které neproběhly.
3. Porovnání konzistence dat u requestů proběhlých.

<details>

<summary>Exportovaná data před a po testu</summary>

   Budeme porovnávat 2 sad dat exportovaných z databáze. Exportovaných před testem a exportovaných po testu <br>
   Všechny data jsou uložena ve složce [zde](https://github.com/jonasRower/Testing-Engeto-Project-2/tree/main/MD/md/results_tests/POST)
   <br><br>

   1. Před započetím testu si stáhneme data z DB, dle manuálu [export z DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/export_DB.md)
   2.  Test provedeme hromadným spuštěním requestů dle návodu [hromadne spustit testy](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/jak_Spustit_Postman_Hromadne.md)
   3.  Po ukončení testu opět exportujeme aktuální data z DB, dle manuálu [export z DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/export_DB.md) 
   4.  Stáhneme program na porovnávání výsledků [zde](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/Tools/Compare%20csv%20%26%20json/jsons_Csv_Comparator.xlsm). Před spuštěním je potřeba odblokovat makra, můžeme postupovat dle manuálu [jak odblokovat makra](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/odblok_Makro_VBA.md)
   5. Otevřeme soubor
   6. Na Listu "PROGRAM" do buňky A2 vyplníme adresu složky odkud budeme načítat data. Případně lze i vybrat složku klikem na Tlačítko "Složka".
   7. Klikneme na tlačítko "Načti - Porovnej - Ulož data". Jelikož program detekoval 2 soubory csv, které jsou generovány z téže tabulky, nepředpokládá se, že je třeba upravovat jednotlivé sloupce tabulky. Program tedy automaticky porovná data a uloží je do souboru dané složky s názvem složky+.xls. Soubor je uložen [zde](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/results_tests/POST/POST.xlsx)
<br>

Výsledky testu jsou zde:
[vysledky pred a po testu](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/vysledky_POST_pridane.md)
<br>

Manuál ve verzi pdf je zde : <br>
[Popis nástroje pro porovnávání výsledků testů](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/Tools/Compare%20csv%20%26%20json/Porovn%C3%A1v%C3%A1n%C3%AD%20tabulek.pdf)
</details>

<details>

<summary>Porovnání, které requesty proběhy a které neproběhly.</summary>

   1. Před započetím testu si stáhneme data z DB, dle manuálu [export z DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/export_DB.md)
   2. Postupujeme dle manuálu [zde](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/vyhledejId_postup.md)

Výsledky testu jsou zde:
[probehle testy](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/vysledky_POST_probehle.md)

   
</details>

<details>

<summary>Porovnání konzistence dat u requestů proběhlých.</summary>

v souboru 
[zde](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/results_tests/POST/POST.xlsx), můžeme dohledat, že úspěšně jsme vytvořili nové záznamy, kterým bylo přiřazeno id 428 - 460. Řádky se záznamy jsou označené žlutou barvou. <br>

Pro test vytvoříme 2 soubory csv:

1. vyexportujeme do csv [DB id 428-460](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/results_tests/POST_kombinace2/students_202611140835.csv) tabulku z DB s dotazem:
```SQL
SELECT * FROM students WHERE id > 427 and  id < 461
```

   Export můžeme provést dle [manuálu](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/export_DB.md), s rozdílně zadaným    SQL dotazem. Soubor je uložen [zde](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/results_tests/POST_kombinace2/students_202611140835.csv)

2. Csv tabulku, získanou jako výstup, dle manuálu [kombinatorika](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/vyhledejId_postup.md), který je uložen [zde](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/results_tests/POST_kombinace/Comparison/students_20261114070714.csv), nakopírujeme do stejné složky k csv souboru získanému v bodě 1. , data jsou [zde](https://github.com/jonasRower/Testing-Engeto-Project-2/tree/main/MD/md/results_tests/POST_kombinace2).

Test provedeme následovně:
1. Upravíme počet sloupců v tabulkách csv tak, aby se počet sloupců shodoval
2. Stáhneme program na porovnávání výsledků [zde](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/Tools/Compare%20csv%20%26%20json/jsons_Csv_Comparator.xlsm). Před spuštěním je potřeba odblokovat makra, můžeme postupovat dle manuálu [jak odblokovat makra](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/odblok_Makro_VBA.md)
4. Otevřeme soubor
5. Na Listu "PROGRAM" do buňky A2 vyplníme adresu složky odkud budeme načítat data. Případně lze i vybrat složku klikem na Tlačítko "Složka".
6. Klikneme na tlačítko "Načti - Porovnej - Ulož data". Počty sloupců jsme upravili v bodě 1. Program tedy porovná data a uloží je do souboru dané složky s názvem složky+.xls. Soubor je uložen [zde](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/results_tests/POST_kombinace2/POST_kombinace2.xlsx)
<br>

Výsledky testu jsou zde:
[spravne vytvorene zaznamy](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/vysledky_POST_porovnane.md)


</details>

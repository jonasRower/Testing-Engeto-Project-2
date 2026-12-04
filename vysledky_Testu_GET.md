## Výsledky testů GET

Rozdílné jsme nalezli pouze názvy sloupců.<br>
Sloupec "zip_code" byl do tabulky vpravo přidán, kód VBA totiž vyžaduje, aby pro porovnání, obě tabulky obsahovali shodný počet sloupců. <br>
Tudíž Sloupec "zip_code" je v DB navíc. 

Podezřelé hodnoty, např. na řádku s id = 200 jsme ověřovali SQL dotazy s porovnáním s GET requestem, avšak rozdílné hodnoty se nepotvrdili.

![rozdilneSloupce](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/png/vysledkyGet.png)



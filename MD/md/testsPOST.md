# Testy POST

## Obsah
[Úspěšně přidaný záznam do DB](#suc)<br>
[Neúspěšně (opakovaně) přidaný záznam do DB](#unsuc)<br>
[Testování duplicitně přidané hodnoty email](#duplem)<br>
[Testování konzistence request / response - obecné hodnoty](#reqres)<br>
[Testování konzistence request / DBeaver - obecné hodnoty](#reqdb)<br>
[Testování konzistence request / response - prázdné hodnoty](#reqresempt)<br>
[Testování konzistence request / DBeaver - prázdné hodnoty](#reqdbempt)<br>
[Testování speciálních znaků](#speccharpost)<br>
[Testování nevalidních datových typů](#untypepost)<br>
[Testování rozsahu hodnot](#sizepost)<br>
<br><br>



## <a name="suc"></a>Úspěšně přidaný záznam do DB

Úspěšně přidaný záznam, znamená, že pomocí metody POST se zapíší data do DB.

Tělo requestu je:

```json
{
  "firstName": "jonasR1001",
  "lastName": "SOBOTAR101",
  "email": "jb.jb@sob2.jbR6001 ",
  "isEuCitizen": true,
  "numberOfFailedStudies": 0
}
```

Postman vypíše odezvu:

```json
{
    "id": 472,
    "firstName": "jonasR1001",
    "lastName": "SOBOTAR101",
    "email": "jb.jb@sob2.jbR6001 ",
    "isEuCitizen": true,
    "numberOfFailedStudies": 0
}
```
Status Code : <br>
201 Created <br>
A new resource was created successfully.
<br><br>

Přidanému záznamu bylo přiřazeno id = 472. Dle přiřazeného id dohledáme ostatní data záznamu v DBeveru.
```SQL
SELECT * FROM students WHERE id = 472
```
DBeaver vrací:

| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 472   | jonasR1001      | SOBOTAR101    | jb.jb@sob2.jbR6001  | True   |  0                         |


Záznam byl přidán úspěšně
<br><br>

## <a name="unsuc"></a>Neúspěšně (opakovaně) přidaný záznam do DB

Opakujeme request znovu, Tělo requestu je stejné:

```json
{
  "firstName": "jonasR1001",
  "lastName": "SOBOTAR101",
  "email": "jb.jb@sob2.jbR6001 ",
  "isEuCitizen": true,
  "numberOfFailedStudies": 0
}
```

Postman vypíše odezvu:

```json
{
    "detail": "Student with the same e-mail already exists",
    "code": "STUDENT_EMAIL_EXISTS"
}
```
Status Code : <br>
400 Bad Request <br>
The server could not understand the request. Maybe a bad syntax?

Exportováním dat z DBeveru před a po testu a porovnáním, se můžeme přesvědčit, že skutečně žádná jiná data přidána do DB nejsou.
Manuál je zde: [export z DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/export_DB.md)
<br><br>

## <a name="duplem"></a>Testování duplicitně přidané hodnoty email

Vyhledáme první námi zadaný záznam s first_name = 'jonasR' v DBeaveru
```SQL
SELECT MIN(id) FROM students WHERE last_name IS NULL
```

DBeaver vrací:
| min     |  
| -------- |
| 428 |

První námi vytvořený záznam má tedy id = 428

Vyhledáme tedy všechny hodnoty záznamu s id = 428
```SQL
SELECT * FROM students WHERE id = 428
```
DBeaver vrací:

| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 428   | jonasR      | SOBOTAR    | jb.jb@sob2.jbR | True   |  0                         |

Dle dokumentace k testům [doc](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/README.md#doc), vložíme tělo requestu :

```json
{
  "firstName": "jonasR",
  "lastName": "SOBOTAR",
  "email": "jb.jb@sob2.jbR",
  "isEuCitizen": true,
  "numberOfFailedStudies": 0
}
```

Odezva requestu je následující:
```json
{
    "detail": "Student with the same e-mail already exists",
    "code": "STUDENT_EMAIL_EXISTS"
}
```

Request vrací status code = 400 - Bad Request

Přípravou testovacích dat, se zabývá dokumentace zde [priprava testovacich dat](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/generuj%20GET_POST.md) , podkapitola "Kombinatorika jedinečných hodnot"

Následně jsme pokračovali dle postupu zde, dle bodu 2,
[porovnani probehlych testu](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/md/vysledky_POST_probehle.md)

<a name="tabpost"></a>Níže uvádíme tabulku vyhodnocení testů:

| first_name  | last_name  | email  |  poznámka |  Status code  | Výsledek testu  |
| ----------  | ---------  | -----  | -----------------------  |  ------  |  ------  |
| jonasR101      | SOBOTAR101    | jb.jb@sob2.jbR | pouze hodnota email je duplicitní, ostatní jsou unikátní | 400 |  Passed  |
| jonasR201      | SOBOTAR201    | jb.jb@sob2.jbR101 | všechny hodnoty jsou unikátní | 201 |  Passed  |
| jonasR101      | SOBOTAR101    | jb.jb@sob2.jbR601 |  pouze hodnota email je unikátní, ostatní jsou duplicitní | 201 |  Passed  |

<br><br>

## <a name="reqres"></a>Testování konzistence request / response - obecné hodnoty

V Postmanu vložíme request s tělem:
```json
{
  "firstName": "jonasR2001",
  "lastName": "sobota101",
  "email": "jb.jb@sob2.jbR8001 ",
  "isEuCitizen": true,
  "numberOfFailedStudies": 0
}
```

Odezva requestu je následující:
```json
{
    "id": 474,
    "firstName": "jonasR2001",
    "lastName": "SOBOTA101",
    "email": "jb.jb@sob2.jbR8001 ",
    "isEuCitizen": true,
    "numberOfFailedStudies": 0
}
```

Porovnání zobrazíme v tabulce

| klíč  | hodnota request  | hodnota response  |  Výsledek testu | 
| ----------  | ---------  | ----------------  | --------------  |
| firstName  | jonasR2001  | jonasR2001  | Passed  |
| lastName  | sobota101  | SOBOTA101  | Failed  |
| email  | jb.jb@sob2.jbR8001  | jb.jb@sob2.jbR8001  | Passed  |
| isEuCitizen  | true  | true  | Passed  |
| numberOfFailedStudies  | 0  | 0  | Passed  |

Níže testujeme, zda se převádí opravdu všechna písmena základní abecedy
```json
{
  "firstName": "abcdefghijklmnopqrstuvwxyz",
  "lastName": "abcdefghijklmnopqrstuvwxyz",
  "email": "jb.jb@sob2.abc ",
  "isEuCitizen": true,
  "numberOfFailedStudies": 0
}
```

Odezva requestu je následující:
```json
{
    "id": 475,
    "firstName": "abcdefghijklmnopqrstuvwxyz",
    "lastName": "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
    "email": "jb.jb@sob2.abc ",
    "isEuCitizen": true,
    "numberOfFailedStudies": 0
}
```
Skutečně, všechna písmena základní abecedy se převádí na velká písmena
<br><br>

## <a name="reqdb"></a>Testování konzistence request / DBeaver - obecné hodnoty

Vyhledáme v DBeveru záznam s id = 474
```SQL
SELECT * FROM students WHERE id = 474
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 474   | jonasR2001      | SOBOTA101    | jb.jb@sob2.jbR8001  | True   |  0              |

Vyhodnocení testu zobrazíme v tabulce:

| klíč  | hodnota request  | hodnota DB  |  Výsledek testu | 
| ----------  | ---------  | ----------------  | --------------  |
| firstName  | jonasR2001  | jonasR2001  | Passed  |
| lastName  | sobota101  | SOBOTA101  | Failed  |
| email  | jb.jb@sob2.jbR8001  | jb.jb@sob2.jbR8001  | Passed  |
| isEuCitizen  | true  | true  | Passed  |
| numberOfFailedStudies  | 0  | 0  | Passed  |

Výsledek testu vychází stejně jako při vyhodnocení testu konzistence request / response.
<br><br>

## <a name="reqresempt"></a>Testování konzistence request / response - prázdné hodnoty

V Postmanu vložíme request s tělem:
```json
{
  "firstName": "",
  "lastName":  "",
  "email":  "",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 513,
    "firstName": "",
    "lastName": null,
    "email": "",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

| klíč  | hodnota request  | hodnota response  |  Výsledek testu | 
| ----------  | ---------  | ----------------  | --------------  |
| firstName  | ""  | ""  | Passed  |
| lastName  | ""  | null  | Failed  |
| email  | ""  | ""  | Failed  |
| isEuCitizen  | false  | false  | Passed  |
| numberOfFailedStudies  | 0  | 0  | Passed  |

Atribut email nelze zapisovat jako prázdnou hodnotu. Jelikož pak prázdná hodnota emailu může být hodnotou duplicitní.
<br><br>

## <a name="reqdbempt"></a>Testování konzistence request / DBeaver - prázdné hodnoty

Vyhledáme v DBeveru záznam s id = 513
```SQL
SELECT * FROM students WHERE id = 513
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 513   | ""      | [NULL]    | ""  | False   |  0              |

Vyhodnocení testu zobrazíme v tabulce:

| klíč  | hodnota request  | hodnota DB  |  Výsledek testu | 
| ----------  | ---------  | ----------------  | --------------  |
| firstName  | ""  | ""  | Passed  |
| lastName  | ""  | [NULL]  | Failed  |
| email  | ""  | ""  | Failed  |
| isEuCitizen  | false  | false  | Passed  |
| numberOfFailedStudies  | 0  | 0  | Passed  |

Výsledek testu vychází stejně jako při vyhodnocení testu konzistence request / response. <br>
Atribut email nelze zapisovat jako prázdnou hodnotu. Jelikož pak prázdná hodnota emailu může být hodnotou duplicitní.
<br><br>


## <a name="speccharpost"></a>Testování speciálních znaků

Testování závorek. Tělo requestu:
```json
{
  "firstName": "(){}",
  "lastName": "(){}",
  "email": "(){}",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 476,
    "firstName": "(){}",
    "lastName": "(){}",
    "email": "(){}",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>

Testování vložení requestu s již existujícími hodnotami v DB. Vkládají se speciální znaky. Existující záznam má id = 200.
```json
{
  "firstName": "?:_!/(",
  "lastName": "?:_!/(",
  "email": "?:_!/(",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 477,
    "firstName": "?:_!/(",
    "lastName": "?:_!/(",
    "email": "?:_!/(",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>


Testování vložení requestu s již existujícími hodnotami v DB. Vkládají se speciální znaky. Existující záznam má id = 148.
```json
{
  "firstName": ">$ß¤×÷¨¸>$ß¤×÷¨¸@seznam.",
  "lastName": ">$ß¤×÷¨¸>$ß¤×÷¨¸@seznam.",
  "email": "musi byt neco jineho, jinak to nefunguje2",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 480,
    "firstName": ">$ß¤×÷¨¸>$ß¤×÷¨¸@seznam.",
    "lastName": ">$SS¤×÷¨¸>$SS¤×÷¨¸@SEZNAM.",
    "email": "musi byt neco jineho, jinak to nefunguje2",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>

Testování tabulátoru. Request:
```json
{
  "firstName": "    ",
  "lastName": " ",
  "email": "    ",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 482,
    "firstName": "    ",
    "lastName": " ",
    "email": "    ",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>

<a name="asc9post"></a>Testování speciálního znaku ASCII 9 viz zde: [ASCII 9](https://www.ascii-code.com/9)
```json
{
  "firstName": "	",
  "lastName":  "	",
  "email":  "	",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}

```

Odezva:
```json
{
    "detail": "body -> 19: JSON decode error",
    "code": "VALIDATION_ERROR"
}
```

Status Code: 
422 Unprocessable Entity (WebDAV) (RFC 4918) <br>
The request was well-formed but had semantic errors.
<br><br>


Testování vložení requestu s již existujícími hodnotami v DB. Vkládají se speciální znaky. Existující záznam má id = 41.
```json
{
  "firstName": "' OR 1=1 --",
  "lastName": "' OR 1=1 --",
  "email": "' OR 1=1 --",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 478,
    "firstName": "' OR 1=1 --",
    "lastName": "' OR 1=1 --",
    "email": "' OR 1=1 --",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code: 201
<br><br>

<a name="prehlapost"></a>Přehlasovaná písmena
```json
{
  "firstName": " ä, ö, ü Ä, Ö, Ü, ë, ï, ÿ",
  "lastName": " ä, ö, ü Ä, Ö, Ü, ë, ï, ÿ",
  "email": " ä, ö, ü Ä, Ö, Ü, ë, ï, ÿ",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 483,
    "firstName": " ä, ö, ü Ä, Ö, Ü, ë, ï, ÿ",
    "lastName": " Ä, Ö, Ü Ä, Ö, Ü, Ë, Ï, Ÿ",
    "email": " ä, ö, ü Ä, Ö, Ü, ë, ï, ÿ",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>


Testování znaku ASCII 32 [ASCII 32](https://www.ascii-code.com/32)
```json
{
  "firstName": "     toto je znak pro Ascii = 32",
  "lastName":  "     toto je znak pro Ascii = 32",
  "email":  "     toto je znak pro Ascii = 32",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 507,
    "firstName": "     toto je znak pro Ascii = 32",
    "lastName": "     TOTO JE ZNAK PRO ASCII = 32",
    "email": "     toto je znak pro Ascii = 32",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>


Další speciální znaky ASCII 33 - 39
```json
{
  "firstName": "! % $ & ' #  ASCII 33 - 39",
  "lastName":  "! % $ & ' #  ASCII 33 - 39",
  "email":  "! % $ & ' #  ASCII 33 - 39",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 508,
    "firstName": "! % $ & ' #  ASCII 33 - 39",
    "lastName": "! % $ & ' #  ASCII 33 - 39",
    "email": "! % $ & ' #  ASCII 33 - 39",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>



Další speciální znaky ASCII 94 - 96
```json
{
  "firstName": "^ _ `  ASCII 94 - 96",
  "lastName":  "^ _ `  ASCII 94 - 96",
  "email":  "^ _ `  ASCII 94 - 96",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 509,
    "firstName": "^ _ `  ASCII 94 - 96",
    "lastName": "^ _ `  ASCII 94 - 96",
    "email": "^ _ `  ASCII 94 - 96",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>


<a name="lompost"></a>Testování zpětného lomítka "\\". <br>
Zpětné lomítko zadané samostatně je vnímáno jako tzv. Escape znak. Aby bylo zapsáno jako lomítko, je potřeba zadat "\\\\"  


```json
  {
  "firstName": "\\",
  "lastName": "\\",
  "email": "\\",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
  }
```

Odezva:
```json
{
    "id": 567,
    "firstName": "\\",
    "lastName": "\\",
    "email": "\\",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>

Vyhledáme v DBeveru záznam s id = 567
```SQL
SELECT * FROM students WHERE id = 567
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 567   |   \    | \    | \  | False   |  0              |


Testování znaku "+". <br>
```json
{
  "firstName": "+",
  "lastName": "+",
  "email": "+",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```
Odezva:
```json
{
    "id": 569,
    "firstName": "+",
    "lastName": "+",
    "email": "+",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>


## <a name="untypepost"></a>Testování nevalidních datových typů

<a name="fnamepost"></a>Nevalidní datový typ u "firstName"
```json
{
  "firstName": 0,
  "lastName":  "",
  "email":  "",
  "isEuCitizen": true,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "detail": "body -> firstName: Input should be a valid string",
    "code": "VALIDATION_ERROR"
}
```

Status Code:
422 Unprocessable Entity (WebDAV) (RFC 4918) <br>
The request was well-formed but had semantic errors.
<br><br>


<a name="lnamepost"></a>Nevalidní datový typ u "lastName"
```json
{
  "firstName": "",
  "lastName":  0,
  "email":  "",
  "isEuCitizen": true,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "detail": "body -> lastName: Input should be a valid string",
    "code": "VALIDATION_ERROR"
}
```

Status Code:
422 Unprocessable Entity (WebDAV) (RFC 4918) <br>
The request was well-formed but had semantic errors.
<br><br>


<a name="unempost"></a>Nevalidní datový typ u "email"
```json
{
  "firstName": "",
  "lastName":  "",
  "email":  0,
  "isEuCitizen": true,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "detail": "body -> email: Input should be a valid string",
    "code": "VALIDATION_ERROR"
}
```

Status Code:
422 Unprocessable Entity (WebDAV) (RFC 4918) <br>
The request was well-formed but had semantic errors.
<br><br>


<a name="citiz0post"></a>Nevalidní datový typ u "isEuCitizen = 0"
```json
{
  "firstName": "",
  "lastName":  "",
  "email":  "",
  "isEuCitizen": 0,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 516,
    "firstName": "",
    "lastName": null,
    "email": "",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>

Očekávám však Status Code, jako u předchozích requestů, tedy 422. Ověříme zda záznam, byl skutečně přidán:

Vyhledáme v DBeveru záznam s id = 516
```SQL
SELECT * FROM students WHERE id = 516
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 516   | ""      | [NULL]    | ""  | false   |  0              |

Závěr: záznam by neměl být přidán


<a name="citiz1post"></a>Nevalidní datový typ u "isEuCitizen = 1"
```json
{
  "firstName": "",
  "lastName":  "",
  "email":  "",
  "isEuCitizen": 1,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 521,
    "firstName": "",
    "lastName": null,
    "email": "",
    "isEuCitizen": true,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>

Očekávám však Status Code = 422. Jedná se o nevalidní vstup. Ověříme zda záznam, byl skutečně přidán:

Vyhledáme v DBeveru záznam s id = 521
```SQL
SELECT * FROM students WHERE id = 521
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 521   | ""      | [NULL]    | ""  | true   |  0              |

Záznam byl tedy vytvořen. Neměl by být.

<br><br>

<a name="citiz2post"></a>NNevalidní datový typ u "isEuCitizen = 2"
```json
{
  "firstName": "",
  "lastName":  "",
  "email":  "",
  "isEuCitizen": 2,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "detail": "body -> isEuCitizen: Input should be a valid boolean, unable to interpret input",
    "code": "VALIDATION_ERROR"
}
```

Status Code:
422 Unprocessable Entity (WebDAV) (RFC 4918) <br>
The request was well-formed but had semantic errors.
<br><br>

<a name="floatpost"><a/>Vstup "numberOfFailedStudies" očekává celočíselnou hodnotu typu Integer, jako vstup. Testujeme zda velice malá hodnota, datového typu Double je akceptovatelná.

```json
{
  "firstName": "",
  "lastName":  "",
  "email":  "",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0.0000000000000000000000000000000000000001
}
```

Odezva:
```json
{
    "detail": "body -> numberOfFailedStudies: Input should be a valid integer, got a number with a fractional part",
    "code": "VALIDATION_ERROR"
}
```

Status Code:
422 Unprocessable Entity (WebDAV) (RFC 4918) <br>
The request was well-formed but had semantic errors.
<br><br>

<a name="numbfpost"></a>Testujeme "numberOfFailedStudies" na vstup boolean (false)

```json
{
  "firstName": "",
  "lastName":  "",
  "email":  "",
  "isEuCitizen": false,
  "numberOfFailedStudies": false
}
```

Odezva:
```json
{
    "id": 525,
    "firstName": "",
    "lastName": null,
    "email": "",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>

Očekávám však Status Code = 422. Jedná se o nevalidní vstup. Ověříme zda záznam, byl skutečně přidán:

Vyhledáme v DBeveru záznam s id = 525
```SQL
SELECT * FROM students WHERE id = 525
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 525   | ""      | [NULL]    | ""  | false   |  0              |

Záznam byl tedy vytvořen. Neměl by být.
<br><br>

<a name="numbtpost"></a>Testujeme "numberOfFailedStudies" na vstup boolean (true)

```json
{
  "firstName": "",
  "lastName":  "",
  "email":  "",
  "isEuCitizen": false,
  "numberOfFailedStudies": true
}
```

Odezva:
```json
{
    "id": 526,
    "firstName": "",
    "lastName": null,
    "email": "",
    "isEuCitizen": false,
    "numberOfFailedStudies": 1
}
```

Status Code 201
<br><br>

Očekávám však Status Code = 422. Jedná se o nevalidní vstup. Ověříme zda záznam, byl skutečně přidán:

Vyhledáme v DBeveru záznam s id = 526
```SQL
SELECT * FROM students WHERE id = 526
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 526   | ""      | [NULL]    | ""  | false   |  1              |

Záznam byl tedy vytvořen. Neměl by být.
<br><br>


<a name="numbempost"></a>Testujeme "numberOfFailedStudies" na vstup typu String. Prázdný vstup ("")

```json
{
  "firstName": "",
  "lastName":  "",
  "email":  "",
  "isEuCitizen": false,
  "numberOfFailedStudies": ""
}
```

Odezva:
```json
{
    "detail": "body -> numberOfFailedStudies: Input should be a valid integer, unable to parse string as an integer",
    "code": "VALIDATION_ERROR"
}
```

Status Code:
422 Unprocessable Entity (WebDAV) (RFC 4918) <br>
The request was well-formed but had semantic errors
<br><br>

Stejný výsledek obdržíme i po zadání např. speciálního znaku.
<br><br>

## <a name="sizepost"></a>Testování rozsahu hodnot

Testujeme rozsah celočíselných hodnot "numberOfFailedStudies". <br>
Rozsah hodnot typu Integer je dle [Microsoft Learn](https://learn.microsoft.com/cs-cz/cpp/c-language/range-of-integer-values?view=msvc-170) v rozmezí -2147483648 - 2147483647 pro signed long. <br>
<a name="maxpost"></a>testujeme tedy hodnotu 2147483648, tedy o 1 větší než maximální rozsah.

```json
{
  "firstName": "",
  "lastName":  "",
  "email":  "",
  "isEuCitizen": false,
  "numberOfFailedStudies": 2147483648
}
```

Odezva:
```json
{
    "detail": "Internal server error",
    "code": "INTERNAL_SERVER_ERROR"
}
```

Status Code:
500 Internal Server Error <br>
The server has encountered a situation it does not know how to handle.
<br><br>

<a name="minpost"></a>Testujeme záporné hodnoty
```json
{
  "firstName": "",
  "lastName":  "",
  "email":  "",
  "isEuCitizen": false,
  "numberOfFailedStudies": -1
}
```

Odezva:
```json
{
    "detail": "body -> numberOfFailedStudies: Input should be greater than or equal to 0",
    "code": "VALIDATION_ERROR"
}
```

Status Code:
422 Unprocessable Entity (WebDAV) (RFC 4918) <br>
The request was well-formed but had semantic errors.
<br><br>

Testujeme předpokládanou maximální kladnou hodnotu v rámci rozmezí signed long
```json
{
  "firstName": "",
  "lastName":  "",
  "email":  "",
  "isEuCitizen": false,
  "numberOfFailedStudies": 2147483647
}
```

Odezva:
```json
{
    "id": 527,
    "firstName": "",
    "lastName": null,
    "email": "",
    "isEuCitizen": false,
    "numberOfFailedStudies": 2147483647
}
```

Ověříme zda záznam je zapsán do DB
```SQL
SELECT * FROM students WHERE id = 527
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 526   | ""      | [NULL]    | ""  | false   |  2,147,483,647              |

Záznam byl tedy úspěšně přidán.
<br><br>


Rozsah hodnot je tedy v rozmezí 0 - 2147483647   ( 2 147 483 647 )


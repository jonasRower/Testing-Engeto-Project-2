# Testy PUT

## Obsah
[Úspěšně změněný záznam v DB](#sucput)<br>
[Opakovaně změněný záznam v DB](#repput)<br>
[Testování změny hodnoty email, na duplicitní](#duplemput)<br>
[Testování změny velikosti písmen](#fontput)<br>
[Testování změny na /main/MD/md hodnoty](#emptput)<br>
[Testování změny na speciální znaky](#speccharput)<br>
[Testování nevalidních datových typů](#untypeput)<br>
[Testování změny rozsahu hodnot](#sizeput)<br>
<br><br>

## <a name="sucput"></a>Úspěšně změněný záznam v DB

Metodou PUT změníme data námi vytvořeného záznamu v DB. ID záznamu = 428.

Url Requestu je:
https://test-app.engeto.cz/students/428

Tělo requestu je:

```json
{
  "firstName": "jonasRB",
  "lastName": "SOBOTARB",
  "email": "jb.jb@sob2.jbRB",
  "isEuCitizen": false,
  "numberOfFailedStudies": 1
}
```

Postman vypíše odezvu:

```json
{
    "id": 428,
    "firstName": "jonasRB",
    "lastName": "SOBOTARB",
    "email": "jb.jb@sob2.jbRB",
    "isEuCitizen": false,
    "numberOfFailedStudies": 1
}
```
Status Code : <br>
200 OK
Request successful. The server has responded as required
<br><br>


Ověříme data v DB.
```SQL
SELECT * FROM students WHERE id = 428
```
DBeaver vrací:

| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 428   | jonasRB      | SOBOTARB    | jb.jb@sob2.jbRB  | False   |  1                         |


Záznam byl změněn úspěšně
<br><br>

## <a name="repput"></a>Opakovaně změněný záznam v DB

Zadáme request stejný, jako v příkladě výše, url:

https://test-app.engeto.cz/students/428

Tělo requestu je stejné:

```json
{
  "firstName": "jonasRB",
  "lastName": "SOBOTARB",
  "email": "jb.jb@sob2.jbRB",
  "isEuCitizen": false,
  "numberOfFailedStudies": 1
}
```

Postman vypíše odezvu:

```json
{
    "id": 428,
    "firstName": "jonasRB",
    "lastName": "SOBOTARB",
    "email": "jb.jb@sob2.jbRB",
    "isEuCitizen": true,
    "numberOfFailedStudies": 1
}
```
Status Code : <br>
200 OK
Request successful. The server has responded as required
<br><br>


Ověříme data v DB.
```SQL
SELECT * FROM students WHERE id = 428
```
DBeaver vrací:

| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 428   | jonasRB      | SOBOTARB    | jb.jb@sob2.jbRB  | True   |  1                         |

V tabulce níže porovnáme výsledky obou testů:

| klíč    | hodnota - 1. test  | hodnota - 2. test   | Výsledek testu  |
| ----    | -----------------  | -----------------  | -----------------  |
| id    | 428  | 428  | Passed |
| first_name    | jonasRB  | jonasRB  | Passed | 
| last_name    | SOBOTARB  | SOBOTARB  | Passed |
| email    | jb.jb@sob2.jbRB  | jb.jb@sob2.jbRB  | Passed |
| is_eu_citizen    | False  | True  | Failed |
| number_of_failed_studies    | 1  | 1  | Passed |

Se změnou záznamu, v případě, se mění "is_eu_citizen" na False -> při dalším testu na True -> při dalším testu na False -> True -> False -> ...
<br><br>

## <a name="duplemput"></a>Testování změny hodnoty email, na duplicitní

Změníme hodnotu email u id = 475 na hodnotu email rovnu id = 428

Ověříme data v DB u id = 475.
```SQL
SELECT * FROM students WHERE id = 475
```
DBeaver vrací:

| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 475   | abcdefghijklmnopqrstuvwxyz      | ABCDEFGHIJKLMNOPQRSTUVWXYZ    | jb.jb@sob2.abc   | True   |  0   |

Zjistíme hodnotu email u id = 428

```SQL
SELECT * FROM students WHERE id = 428
```
|  email  | 
|  ---------------  |
|  jb.jb@sob2.jbRB  |

Přepíšeme hodnotu email pro id = 475. <br>
Metoda PUT, Url: <br>
https://test-app.engeto.cz/students/475

<br>
Tělo requestu:

```json
{
    "firstName": "abcdefghijklmnopqrstuvwxyz",
    "lastName": "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
    "email": "jb.jb@sob2.jbRB",
    "isEuCitizen": true,
    "numberOfFailedStudies": 0
}
```

Postman vypíše odezvu:

```json
{
    "id": 475,
    "firstName": "abcdefghijklmnopqrstuvwxyz",
    "lastName": "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
    "email": "jb.jb@sob2.jbRB",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```
Status Code : <br>
200 OK
Request successful. The server has responded as required
<br><br>

Zjistíme všechny záznamy mající email = 'jb.jb@sob2.jbRB'
```SQL
SELECT id FROM students where email = 'jb.jb@sob2.jbRB'
```
DBeaver vrací:
|  id  | 
|  ---  |
|  428  |
|  475  |

DBever vrátil 2 záznamy, tudíž id pro oba záznamy je duplicitní. <br><br>

Dotazem níže se můžeme přesvědčit o existenci duplicitních hodnot atributu email. Dokonce nalezneme v DB i záznamy pro více než 2 duplicitní hodnoty, pomocí dotazu:
```SQL
SELECT * FROM (
   SELECT email, COUNT(*) as pocet_emailu
   FROM students
   GROUP BY email
) z_q WHERE pocet_emailu > 2
```

DBeaver vrací:

| email  | pocet_emailu  | 
| ----- | ----------  | 
| [NULL]    |  86   |
| invalid   |  3   |
| blekota@mekota.cz  |  3   |
| Wellington_Mosciski@seznam.cz  |  3   |
|   |  37   |
| john@doe.cz |  6   |
| Humberto91@hotmail.com |  8   |



<br><br>

## <a name="fontput"></a>Testování změny velikosti písmen

V Metodě POST byl nalezen defekt, kde se písmena u atributu "lastName" měnila na velká. Test provedeme i zde. <br>

Tělo requestu je:

```json
{
  "firstName": "ocekavam ze zmenim hodnotu na mala pismena",
  "lastName":  "u metody post se zmenili pismena na velka",
  "email":  "ocekavam ze zmenim hodnotu na mala pismena",
  "isEuCitizen": true,
  "numberOfFailedStudies": 0
}
```

Postman vypíše odezvu:

```json
{
    "id": 428,
    "firstName": "ocekavam ze zmenim hodnotu na mala pismena",
    "lastName": "u metody post se zmenili pismena na velka",
    "email": "ocekavam ze zmenim hodnotu na mala pismena",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```
Status Code : <br>
200 OK
Request successful. The server has responded as required
<br><br>

Po zadání dotazu v DB.
```SQL
SELECT * FROM students WHERE id = 428
```
DB vrací data celého záznamu malými písmeny.
<br><br>

##  <a name="emptput"></a>Testování změny na /main/MD/md hodnoty

Změníme data námi vytvořeného záznamu v DB. ID záznamu = 428.

Url Requestu je:
https://test-app.engeto.cz/students/428

Tělo requestu je:

```json
{
  "firstName": "",
  "lastName": "",
  "email": "",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```

Postman vypíše odezvu:

```json
{
    "id": 428,
    "firstName": "",
    "lastName": "",
    "email": "",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```
Status Code : <br>
200 OK
Request successful. The server has responded as required
<br><br>


Ověříme data v DB.
```SQL
SELECT * FROM students WHERE id = 428
```
DBeaver vrací:

| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 428   | ""      | ""    | ""  | False   |  0                         |


Záznam byl změněn úspěšně
<br><br>

Hodnotu atributu lze tedy změnit na prázdnou hodnotu, tedy i na prázdnou, duplicitní hodnotu 
<br><br>

## <a name="speccharput"></a>Testování změny na speciální znaky

Url Requestu je:
https://test-app.engeto.cz/students/428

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
    "id": 428,
    "firstName": "(){}",
    "lastName": "(){}",
    "email": "(){}",
    "isEuCitizen": true,
    "numberOfFailedStudies": 0
}
```

Status Code 200
<br><br>


Testování speciálních znaků. Tělo requestu:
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
    "id": 428,
    "firstName": "?:_!/(",
    "lastName": "?:_!/(",
    "email": "?:_!/(",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 200
<br><br>


Testování speciálních znaků. Tělo requestu:
```json
{
  "firstName": ">$ß¤×÷¨¸>$ß¤×÷¨¸@seznam.",
  "lastName": ">$ß¤×÷¨¸>$ß¤×÷¨¸@seznam.",
  "email": "muze byt cokoliv",
  "isEuCitizen": false,
  "numberOfFailedStudies": 0
}
```

Odezva:
```json
{
    "id": 428,
    "firstName": ">$ß¤×÷¨¸>$ß¤×÷¨¸@seznam.",
    "lastName": ">$ß¤×÷¨¸>$ß¤×÷¨¸@seznam.",
    "email": "muze byt cokoliv",
    "isEuCitizen": true,
    "numberOfFailedStudies": 0
}
```

Status Code 200
<br><br>


Testování změny na tabulátor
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
    "id": 428,
    "firstName": "    ",
    "lastName": " ",
    "email": "    ",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 200
<br><br>


<a name="asc9put"></a>Testování změny na znak ASCII 9: [ASCII 9](https://www.ascii-code.com/9)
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


Testování speciálních znaků. Tělo requestu:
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
    "id": 428,
    "firstName": "' OR 1=1 --",
    "lastName": "' OR 1=1 --",
    "email": "' OR 1=1 --",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 200
<br><br>


<a name="prehlaput"></a>Přehlasovaná písmena:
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
    "id": 428,
    "firstName": " ä, ö, ü Ä, Ö, Ü, ë, ï, ÿ",
    "lastName": " ä, ö, ü Ä, Ö, Ü, ë, ï, ÿ",
    "email": " ä, ö, ü Ä, Ö, Ü, ë, ï, ÿ",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 200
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
    "id": 428,
    "firstName": "     toto je znak pro Ascii = 32",
    "lastName": "     toto je znak pro Ascii = 32",
    "email": "     toto je znak pro Ascii = 32",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 200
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
    "id": 428,
    "firstName": "! % $ & ' #  ASCII 33 - 39",
    "lastName": "! % $ & ' #  ASCII 33 - 39",
    "email": "! % $ & ' #  ASCII 33 - 39",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 200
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
    "id": 428,
    "firstName": "^ _ `  ASCII 94 - 96",
    "lastName": "^ _ `  ASCII 94 - 96",
    "email": "^ _ `  ASCII 94 - 96",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 200
<br><br>


<a name="lomput"></a>Testování zpětného lomítka "\\". <br>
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
    "id": 428,
    "firstName": "\\",
    "lastName": "\\",
    "email": "\\",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 200
<br><br>

Vyhledáme v DBeveru záznam s id = 428
```SQL
SELECT * FROM students WHERE id = 428
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 428   |   \    | \    | \  | False   |  0              |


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
    "id": 428,
    "firstName": "+",
    "lastName": "+",
    "email": "+",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>


## <a name="untypeput"></a>Testování nevalidních datových typů

<a name="fnameput"></a>Nevalidní datový typ u "firstName"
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


<a name="lnameput"></a>Nevalidní datový typ u "lastName"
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


<a name="unemput"></a>Nevalidní datový typ u "email"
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


<a name="citiz0put"></a>Nevalidní datový typ u "isEuCitizen = 0"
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
    "id": 428,
    "firstName": "",
    "lastName": null,
    "email": "",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>

Očekávám však Status Code, jako u předchozích requestů, tedy 422. Ověříme zda záznam, byl skutečně změněm:

Vyhledáme v DBeveru záznam s id = 428
```SQL
SELECT * FROM students WHERE id = 428
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 428   | ""      | [NULL]    | ""  | false   |  0              |

Závěr: záznam by neměl být měněm.
<br><br>

Opětovné nevalidní zadání datového typu u "isEuCitizen = 0"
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
    "id": 428,
    "firstName": "",
    "lastName": null,
    "email": "",
    "isEuCitizen": true,
    "numberOfFailedStudies": 0
}
```

Status Code 200
<br><br>

Očekávám však Status Code, jako u předchozích requestů, tedy 422. Ověříme zda záznam, byl skutečně změněm:

Vyhledáme v DBeveru záznam s id = 428
```SQL
SELECT * FROM students WHERE id = 428
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 428   | ""      | [NULL]    | ""  | true   |  0              |

Závěr: s každým nevalidním vstupem (hodnotou 0 nebo 1) u atributu "isEuCitizen" se mění jeho hodnota, bez ohledu zda se jedná o 1 nebo 0. Touto problematikou jsme se zabývali v kapitole [Opakovaně změněný záznam v DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPUT.md#repput)
<br><br>

<a name="citiz1put"></a>Nevalidní datový typ u "isEuCitizen = 1"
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
    "id": 428,
    "firstName": "",
    "lastName": null,
    "email": "",
    "isEuCitizen": true,
    "numberOfFailedStudies": 0
}
```

Status Code 201
<br><br>

Očekávám však Status Code, jako u předchozích requestů, tedy 422. Ověříme zda záznam, byl skutečně změněm:

Vyhledáme v DBeveru záznam s id = 428
```SQL
SELECT * FROM students WHERE id = 428
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 428   | ""      | [NULL]    | ""  | true   |  0              |

Závěr: záznam by neměl být měněm.
<br><br>

<a name="citiz2put"></a>Nevalidní datový typ u "isEuCitizen = 2"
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

<a name="numbtput"></a>Nevalidní datový typ u "numberOfFailedStudies = true"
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
    "id": 428,
    "firstName": "",
    "lastName": "",
    "email": "",
    "isEuCitizen": false,
    "numberOfFailedStudies": 1
}
```

Status Code 200
<br><br>


Očekávám však Status Code, jako u předchozích requestů, tedy 422. Ověříme zda záznam, byl skutečně změněm:

Vyhledáme v DBeveru záznam s id = 428
```SQL
SELECT * FROM students WHERE id = 428
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 428   | ""      | ""    | ""  | false   |  1              |

Závěr: záznam by neměl být měněm.
<br><br>


<a name="numbfput"></a>Nevalidní datový typ u "numberOfFailedStudies = false"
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
    "id": 428,
    "firstName": "",
    "lastName": "",
    "email": "",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```

Status Code 200
<br><br>


Očekávám však Status Code, jako u předchozích requestů, tedy 422. Ověříme zda záznam, byl skutečně změněm:

Vyhledáme v DBeveru záznam s id = 428
```SQL
SELECT * FROM students WHERE id = 428
```

DBever vrací data:
| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 428   | ""      | ""    | ""  | false   |  0              |

Závěr: záznam by neměl být měněm.
<br><br>

<a name="numbemput"></a>Testujeme "numberOfFailedStudies" na vstup typu String. Prázdný vstup ("")
 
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


## <a name="sizeput"></a>Testování změny rozsahu hodnot

Testujeme rozsah celočíselných hodnot "numberOfFailedStudies". <br>
Rozsah hodnot typu Integer je dle [Microsoft Learn](https://learn.microsoft.com/cs-cz/cpp/c-language/range-of-integer-values?view=msvc-170) v rozmezí -2147483648 - 2147483647 pro signed long. <br>
<a name="maxput"></a>testujeme tedy hodnotu 2147483648, tedy o 1 větší než maximální rozsah.

Metoda PUT, Url:
https://test-app.engeto.cz/students/428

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

<a name="minput"></a>Testujeme záporné hodnoty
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

Záznam byl tedy úspěšně změněn.
<br><br>


Rozsah hodnot je tedy v rozmezí 0 - 2147483647   ( 2 147 483 647 )




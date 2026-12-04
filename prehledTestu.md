# Přehled testů

ještš chybí False->True

| Předmět testování     | DB  | GET  | POST  | PUT  | DELETE  |  Výsledek testu  | odkaz na bug ID | odkaz na dokumentaci |
| -------- | ------- | --------  | --------  | --------  | --------  | --------  | --------  | --------  |
| Rozdílné názvy atributu | id | id  | id  | id  |   | Passed  |  | [DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/dataDBever.md#exist) |
| Rozdílné názvy atributu | first_name | firstName  | firstName  | firstName  |   | Failed  | 1  | [DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/dataDBever.md#exist) |
| Rozdílné názvy atributu | last_name | lastName  | lastName  | lastName  |   | Failed  | 2  | [DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/dataDBever.md#exist) |
| Rozdílné názvy atributu | email | email  | email  | email  |   | Passed  |  | [DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/dataDBever.md#exist) |
| Rozdílné názvy atributu | is_eu_citizen | isEuCitizen  | isEuCitizen  | isEuCitizen  |   | Failed  | 3 | [DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/dataDBever.md#exist) |
| Rozdílné názvy atributu | zip_code | {chybí}  | {chybí}   | {chybí}   |   | Failed  | 5  | [DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/dataDBever.md#exist) |
| Rozdílné názvy atributu | number_of_failed_studies | numberOfFailedStudies  | numberOfFailedStudies   | numberOfFailedStudies   |   | Failed  | 4  | [DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/dataDBever.md#exist) |
| Prázdná hodnota (NULL) | (NULL) | (NULL)  |    |   |   | Passed  |  | [GET](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsGET.md#emptyval) |
| Nevyplněná hodnota ('') | ('') | ('')  |    | ('')  |   | Passed  |  | [GET](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsGET.md#ufval)<br>[PUT](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPUT.md#emptput) |
| Nevyplněná hodnota ('') |      |       | U Atributu lastName se zapisuje jako (Null)   |       |   | Failed | 6 | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#reqresempt)<br>[POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#reqdbempt)
| Musí email obsahovat @? | Nemusí | Nemusí  |    |   |   | Passed  |  | [GET](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsGET.md#emzav) |
| Může email začínat @? | Může | Může  |    |   |   | Passed  |  | [GET](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsGET.md#emzavzac) |
| Může email končit @? | Může | Může  |    |   |   | Passed  |  | [GET](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsGET.md#emzavkon) |
| Nelze přidat duplicitní email |  |   | Nelze, email nesmí být duplicitní |  |   | Passed  |  | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#duplem) |
| Lze email změnit na ('') |  |   |  | Lze, ale neměl by, jelikož se může duplikovat |   | Failed  | 7 | [PUT](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPUT.md#duplemput) |
| Speciální znaky ?;(){}\?:_!/>$ß¤×÷¨+-¸ {tabulátor} {ASCII 32-39} {ASCII 94-96}| V Pořádku | V Pořádku  |  V Pořádku  | V Pořádku  |   | Passed  |  | [GET](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsGET.md#specchar)<br>[POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#speccharpost)<br>[PUT](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPUT.md#speccharput) |
| Speciální znaky {ASCII 9}|   |    |      "detail": "body -> 19: JSON decode error",<br>"code": "VALIDATION_ERROR" |     "detail": "body -> 19: JSON decode error",<br>"code": "VALIDATION_ERROR"  |   | Passed  |  | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#speccharpost)<br>[PUT](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPUT.md#speccharput) |
| Přehlasovaná písmena " ä, ö, ü Ä, Ö, Ü, ë, ï, ÿ" | V Pořádku | V Pořádku | V Pořádku   | V Pořádku  |   | Passed  |  | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#speccharpost)<br>[PUT](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPUT.md#speccharput) |
| Konzistence dat | V Pořádku | V Pořádku  |  |  V Pořádku |   | Passed  |  | [GET](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/README.md#gen)<br>[PUT](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPUT.md#fontput)
| Konzistence dat |  |   | lastName převádí na velká písmena   |  |   | Failed  | 8 | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#reqres)<br>[DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#reqdb) |
| Atribut numberOfFailedStudies lze zadat jako integer |  |   | Neakceptuje velmi malé hodnoty typu Float (Double)  |  |   | Passed  |  | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#fnamepost) |
| Atribut numberOfFailedStudies lze zadat jako Boolean |  |   | Lze zadat True nebo False  |  |   | Failed  | 9 , 10 |
| Rozsah numberOfFailedStudies lze zadat (změnit) v rozmezí |  |   | 0 - 2147483647  | 0 - 2147483647  |   | Passed  |  |
| pouze hodnota email je duplicitní, ostatní jsou unikátní |  |   | nejde přidat  |  |   | Passed  |  |
| pouze hodnota email je duplicitní, ostatní jsou unikátní |  |   |  | Je možno změnit na duplicitní hodnotu |   | Failed  |  |
| hodnoty všech atributů jsou unikátní |  |   | Jde přidat | Jde změnit |   | Passed  |  |
| pouze hodnota email je unikátní, ostatní jsou duplicitní |  |   | Jde přidat | Jde změnit |   | Passed  |  |
| testování zpětného lomítka "\\" |  \\  |   | Je potřeba zadat "\\\\" | Je potřeba zadat "\\\\" |   | Passed  |  |
| datový typ u "firstName" typu Integer |   |   | "detail": "body -> firstName: Input should be a valid string",<br>"code": "VALIDATION_ERROR" | "detail": "body -> firstName: Input should be a valid string",<br>"code": "VALIDATION_ERROR" |   | Passed  |  | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#fnamepost) |
| datový typ u "lastName" typu Integer |   |   | "detail": "body -> lastName: Input should be a valid string",<br>"code": "VALIDATION_ERROR" | "detail": "body -> firstName: Input should be a valid string",<br>"code": "VALIDATION_ERROR" |   | Passed  |  | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#lnamepost) |
| datový typ u "email" typu Integer |   |   | "detail": "body -> email: Input should be a valid string",<br>"code": "VALIDATION_ERROR" | "detail": "body -> email: Input should be a valid string",<br>"code": "VALIDATION_ERROR" |   | Passed  |  | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#unempost) |
| "isEuCitizen" zadat jako 2 a vyšší, nebo -1 a nižší |  |   | "detail": "body -> isEuCitizen: Input should be a valid boolean, unable to interpret input",<br>"code": "VALIDATION_ERROR" | "detail": "body -> isEuCitizen: Input should be a valid boolean, unable to interpret input",<br>"code": "VALIDATION_ERROR" |   | Passed  |  |
| "isEuCitizen" zadat jako 1 nebo 0  |  |   | Měl by vracet stejnou zprávu, jako když zadám 2 | Měl by vracet stejnou zprávu, jako když zadám 2  |   | Failed  |  |
| zadám   "numberOfFailedStudies": 0.0000000000000000000000000000000000000001  |  |   | "detail": "body -> numberOfFailedStudies: Input should be a valid integer, got a number with a fractional part",<br>"code": "VALIDATION_ERROR" | "detail": "body -> numberOfFailedStudies: Input should be a valid integer, got a number with a fractional part",<br>"code": "VALIDATION_ERROR" |   | Passed  |  |
| zadám   "numberOfFailedStudies": false  | 0 |   | zapíše "numberOfFailedStudies": 0 | změní "numberOfFailedStudies": 0 |   | Failed  |  |
| zadám   "numberOfFailedStudies": true  | 1 |   | zapíše "numberOfFailedStudies": 1 | změní "numberOfFailedStudies": 1 |   | Failed  |  |
| zadám   "numberOfFailedStudies": ""  |  |   | "detail": "body -> numberOfFailedStudies: Input should be a valid integer, unable to parse string as an integer",<br>"code": "VALIDATION_ERROR" |  "detail": "body -> numberOfFailedStudies: Input should be a valid integer, unable to parse string as an integer",<br>"code": "VALIDATION_ERROR" |   | Passed  |  |
| zadám   "numberOfFailedStudies": 2147483648  |  |   | "detail": "Internal server error",<br>"code": "INTERNAL_SERVER_ERROR" |  "detail": "Internal server error",<br>"code": "INTERNAL_SERVER_ERROR" |   | Passed  |  |
| zadám   "numberOfFailedStudies": -1  |  |   | "detail": "Internal server error",<br>"code": "INTERNAL_SERVER_ERROR" |  "detail": "Internal server error",<br>"code": "INTERNAL_SERVER_ERROR" |   | Passed  |  |

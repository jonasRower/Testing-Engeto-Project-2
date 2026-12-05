# Bug Report

| Bug ID | Odkaz na doc | Popis chyby   | Metoda | Zapsat do těla requestu | Chybná hodnota | Aktuální Status Code  | Očekávaný Status Code  | Správná hodnota / očekávané chování  
| --------| -------- | ------- | --------  | --------  | --------  | --------  | --------  | --------  |
| 1 | [DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/dataDBever.md#exist) | Jiný atribut v DB, než v Těle Requestu (first_name) | | |  v DB je first_name |  |  | v DB by mělo být firstName  | 
| 2 | [DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/dataDBever.md#exist) | Jiný atribut v DB, než v Těle Requestu (last_name) |  | |  v DB je last_name |  |  | v DB by mělo být lastName  | 
| 3 | [DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/dataDBever.md#exist) | Jiný atribut v DB, než v Těle Requestu (is_eu_citizen) | | |  v DB je is_eu_citizen |  |  | v DB by mělo být isEuCitizen  |
| 4 | [DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/dataDBever.md#exist) | Jiný atribut v DB, než v Těle Requestu (number_of_failed_studies) | | |  v DB je number_of_failed_studies |  |  | v DB by mělo být numberOfFailedStudies  |
| 5 | [DB](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/dataDBever.md#exist) | Přebytečný atribut v DB (zip_code) | | |  V DB je atribut zip_code navíc |  |  | Odebrat sloupec zip_code z tabulky 'students' |
| 6 | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#reqresempt) | U atributu lastName se zapisuje Null | POST | "lastName":  "" | NULL | 201 | 201 |  Měla by být prázdná hodnota ("") |
| 7 | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#reqresempt) | U atributu email nedovolit zapsat prázdnou hodnotu '' | POST | "email":  "" | "" | 201 | 422 |	"detail": "body -> email: Input should be a non-empty string.", "code": "VALIDATION_ERROR" | |
| 8  | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#reqres) | lastName se převádí na velká písmena | POST | "lastName": "abcdefghijklmnopqrstuvwxyz" | ABCDEFGHIJKLMNOPQRSTUVWXYZ | 201 | 201 | "lastName": "abcdefghijklmnopqrstuvwxyz" |
| 9 |  [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#citiz0post) | "isEuCitizen" zadat jako 0 | POST | "isEuCitizen": 0 | "isEuCitizen": false | 201 | 422 | "detail": "body -> isEuCitizen: Input should be a valid boolean, unable to interpret input","code": "VALIDATION_ERROR"  |
| 10 | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#citiz1post) | "isEuCitizen" zadat jako 1 | POST | "isEuCitizen": 1 | "isEuCitizen": true | 201 | 422 | "detail": "body -> isEuCitizen: Input should be a valid boolean, unable to interpret input","code": "VALIDATION_ERROR" |
| 11 | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#numbfpost) | "numberOfFailedStudies" zadat jako false | POST | "numberOfFailedStudies": false | "numberOfFailedStudies": 0 | 201 | 422 | 	"detail": "body -> numberOfFailedStudies: Input should be a valid integer.", "code": "VALIDATION_ERROR" |
| 12 | [POST](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPOST.md#numbtpost) | "numberOfFailedStudies" zadat jako true | POST | "numberOfFailedStudies": true | "numberOfFailedStudies": 0 | 201 | 422 | 	"detail": "body -> numberOfFailedStudies: Input should be a valid integer.", "code": "VALIDATION_ERROR" |
| 13 |  [PUT](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/testsPUT.md#duplemput)  | lze "email" změnit na prázdnou hodnotu (") | PUT |  "email":  "" | "email":  "" | 200 | 422 | 	"detail": "body -> email: Input should be a non-empty string.", "code": "VALIDATION_ERROR" |
| 14 |    | opakovaně změněný záznam mění hodnotu "isEuCitizen" | PUT | "isEuCitizen": "false" | "isEuCitizen": "true" | 200 | 200 | 	"isEuCitizen": "false" |
| 15 |    | opakovaně změněný záznam mění hodnotu "isEuCitizen" | PUT | "isEuCitizen": "true" | "isEuCitizen": "false" | 200 | 200 | 	"isEuCitizen": "true" |
| 16 |    | "isEuCitizen" zadat jako 0 | PUT | "isEuCitizen": 0 | "isEuCitizen": false | 200 | 422 | "detail": "body -> isEuCitizen: Input should be a valid boolean, unable to interpret input","code": "VALIDATION_ERROR"  |
| 17 |    | "isEuCitizen" zadat jako 1 | PUT | "isEuCitizen": 1 | "isEuCitizen": true | 200 | 422 | "detail": "body -> isEuCitizen: Input should be a valid boolean, unable to interpret input","code": "VALIDATION_ERROR" |
| 18 |    | "numberOfFailedStudies" zadat jako false | PUT | "numberOfFailedStudies": false | "numberOfFailedStudies": 0 | 200 | 422 | 	"detail": "body -> numberOfFailedStudies: Input should be a valid integer.", "code": "VALIDATION_ERROR" |
| 19 |    | "numberOfFailedStudies" zadat jako true | PUT | "numberOfFailedStudies": true | "numberOfFailedStudies": 0 | 200 | 422 | 	"detail": "body -> numberOfFailedStudies: Input should be a valid integer.", "code": "VALIDATION_ERROR" |




# Bug Report

| Popis chyby   | Metoda | Test scénář | Chybná hodnota | Správná hodnota / očekávané chování  | Aktuální Status Code  | Očekávaný Status Code  |
| -------- | ------- | --------  | --------  | --------  | --------  | --------  |
| Jiný atribut v DB, než v Těle Requestu (first_name) | | |  v DB je first_name | v DB by mělo být firstName  |  |  |
| Jiný atribut v DB, než v Těle Requestu (last_name) |  | |  v DB je last_name | v DB by mělo být lastName  |  |  |
| Jiný atribut v DB, než v Těle Requestu (is_eu_citizen) | | |  v DB je is_eu_citizen | v DB by mělo být isEuCitizen  |  |  |
| Jiný atribut v DB, než v Těle Requestu (number_of_failed_studies) | | |  v DB je number_of_failed_studies | v DB by mělo být numberOfFailedStudies  |  |  |
| Přebytečný atribut v DB (zip_code) | | |  V DB je atribut zip_code navíc |  Odebrat sloupec zip_code z tabulky 'students' |  |  |
| U atributu lastName se zapisuje Null | POST | Zapíši do těla requestu:<br> "lastName":  "" | NULL |  Měla by být prázdná hodnota ("") | 201 | 201 |
| U atributu email nezapisovat '' | POST | Zapíši do těla requestu:<br> "email":  "" | "" |  Vrátit:<br>"detail": "Student with the same e-mail already exists",<br>"STUDENT_EMAIL_EXISTS" | 201 | 400 |
| lastName se převádí na velká písmena | POST | "lastName": "abcdefghijklmnopqrstuvwxyz" | ABCDEFGHIJKLMNOPQRSTUVWXYZ |   "lastName": "abcdefghijklmnopqrstuvwxyz" | 201 | 201 |
| "isEuCitizen" zadat jako 0 | POST | "isEuCitizen": 0 | "isEuCitizen": false | "detail": "body -> email: Input should be a valid string","code": "VALIDATION_ERROR" | 201 | 422 |
| "isEuCitizen" zadat jako 1 | POST | "isEuCitizen": 0 | "isEuCitizen": true | "detail": "body -> email: Input should be a valid string","code": "VALIDATION_ERROR" | 201 | 422 |




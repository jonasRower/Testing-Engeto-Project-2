# Testy PUT

## Úspěšně změněný záznam v DB

Změníme data námi vytvořeného záznamu v DB. ID záznamu = 428.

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
SELECT * FROM students WHERE id = 472
```
DBeaver vrací:

| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 472   | jonasRB      | SOBOTARB    | jb.jb@sob2.jbRB  | True   |  1                         |


Záznam byla změněna úspěšně
<br><br>

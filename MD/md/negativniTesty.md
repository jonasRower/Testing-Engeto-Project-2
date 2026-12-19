# Negativní testy

Zjistíme nejvyšší id záznamu dotazem do DBeveru
```SQL
{
    SELECT MAX(id) FROM students
}
```

DBever vrací:
| max     |  
| -------- |
| 749 |

Tudíž pro následné testování, id již neexistujícího záznamu bude 750. <br><br>


# Negativní testy - GET

## Testování neexistujícího záznamu:

url: https://test-app.engeto.cz/students/750 <br>
metoda: GET<br>

Pro testovanou metodu GET, vrací:
```json
{
    "detail": "Chyba, nelze najit studenta",
    "code": "NOT_FOUND"
}
```

Status Code: <br>
500 Internal Server Error
The server has encountered a situation it does not know how to handle. <br><br>

Měl by však vracet Status Code:<br>
404 Not Found<br><br>

## Testování nevyplněného Tokenu:

Nevyplníme Bearer token <br>
url: https://test-app.engeto.cz/students/1 <br>
metoda: GET<br>


Pro testovanou metodu GET, vrací:
```json
{
    "detail": "Not authenticated",
    "code": "FORBIDDEN"
}
```

Status Code: 403

Měl by vracet status Code 401 - Unauthorized <br><br>


## Testování špatně zadané url:

Vyplníme Bearer token.<br><br>
Vyplníme url, chybně: <br>
url: https://test-app.engeto.cz/students <br>
metoda: GET<br>

Postman vrací:
```json
{
    "detail": "Method Not Allowed",
    "code": "UNEXPECTED_ERROR"
}
```

Status Code:<br>
405 - Method Not Allowed<br>
Use of the request method is not allowed on the resource.
<br><br>


## Testování chybně zadaného těla requestu:

Zadané tělo requestu v metodě GET nemá vliv na její funkci. <br><br>


# Negativní testy - POST

## Testování nevyplněného Tokenu:

Nevyplníme Bearer token <br>
url: https://test-app.engeto.cz/students/ <br>
metoda: POST<br>

Tělo requestu:
```json
{
        "firstName": "abcdefghijklmnopqrstuvwxyz",
        "lastName": "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
        "email": "mujmail",
        "isEuCitizen": true,
        "numberOfFailedStudies": 0
}
```

Pro testovanou metodu POST, vrací:
```json
{
    "detail": "Not authenticated",
    "code": "FORBIDDEN"
}
```

Status Code: 403

Měl by vracet status Code 401 - Unauthorized <br><br>


## Testování špatně zadané url:

Vyplníme Bearer token.<br><br>
Vyplníme url, chybně: <br>
url: https://test-app.engeto.cz/students/428 <br>
metoda: POST<br>

Tělo requestu:
```json
{
        "firstName": "abcdefghijklmnopqrstuvwxyz",
        "lastName": "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
        "email": "mujmail",
        "isEuCitizen": true,
        "numberOfFailedStudies": 0
}
```

Postman vrací:
```json
{
    "detail": "Method Not Allowed",
    "code": "UNEXPECTED_ERROR"
}
```

Status Code:<br>
405 - Method Not Allowed<br>
Use of the request method is not allowed on the resource.
<br><br>


## Testování prázdného těla requestu:

Vyplníme Bearer token.<br><br>
url: https://test-app.engeto.cz/students <br>
metoda: POST<br>

Tělo requestu:
```json
{

}
```

Postman vrací:
```json
{
    "id": 748,
    "firstName": null,
    "lastName": null,
    "email": null,
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```
Status Code: 201 <br><br>


## Testování chybně zadaného těla requestu:

Vyplníme Bearer token.<br><br>
url: https://test-app.engeto.cz/students <br>
metoda: POST<br>

Tělo requestu:
```json
{
    "klic": "hodnota"
}
```

Postman vrací:
```json
{
    "id": 748,
    "firstName": null,
    "lastName": null,
    "email": null,
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```
Status Code: 201 <br>

Nedefinované atrinuty v těle requestu, tedy nemají na požadavek vliv. <br><br>


# Negativní testy - PUT

## Testování neexistujícího záznamu:

url: https://test-app.engeto.cz/students/750 <br>
metoda: GET<br>

Tělo requestu:
```json
{
        "firstName": "abcdefghijklmnopqrstuvwxyz",
        "lastName": "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
        "email": "mujmail",
        "isEuCitizen": true,
        "numberOfFailedStudies": 0
}
```

Pro testovanou metodu PUT, vrací:
```json
{
    "detail": "Chyba, nelze najit studenta",
    "code": "NOT_FOUND"
}
```

Status Code: <br>
500 Internal Server Error
The server has encountered a situation it does not know how to handle. <br><br>

Měl by však vracet Status Code:<br>
404 Not Found<br><br>

## Testování nevyplněného Tokenu:

Nevyplníme Bearer token <br>
url: https://test-app.engeto.cz/students/428 <br>
metoda: PUT<br>

Tělo requestu:
```json
{
        "firstName": "abcdefghijklmnopqrstuvwxyz",
        "lastName": "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
        "email": "mujmail",
        "isEuCitizen": true,
        "numberOfFailedStudies": 0
}
```


Pro testovanou metodu PUT, vrací:
```json
{
    "detail": "Not authenticated",
    "code": "FORBIDDEN"
}
```

Status Code: 403

Měl by vracet status Code 401 - Unauthorized <br><br>


## Testování špatně zadané url:

Vyplníme Bearer token.<br><br>
Vyplníme url, chybně: <br>
url: https://test-app.engeto.cz/students/428 <br>
metoda: PUT<br>

Tělo requestu:
```json
{
        "firstName": "abcdefghijklmnopqrstuvwxyz",
        "lastName": "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
        "email": "mujmail",
        "isEuCitizen": true,
        "numberOfFailedStudies": 0
}
```

Postman vrací:
```json
{
    "detail": "Method Not Allowed",
    "code": "UNEXPECTED_ERROR"
}
```

Status Code:<br>
405 - Method Not Allowed<br>
Use of the request method is not allowed on the resource.
<br><br>


## Testování prázdného těla requestu:

Vyplníme Bearer token.<br><br>
url: https://test-app.engeto.cz/students/428 <br>
metoda: PUT<br>

Tělo requestu:
```json
{

}
```

Postman vrací:
```json
{
    "detail": "body: Value error, At least one field must be provided for update",
    "code": "VALIDATION_ERROR"
}
```
Status Code: 422 <br><br>


## Testování ne všech zadaných atributů requestu:

Vyplníme Bearer token.<br><br>
url: https://test-app.engeto.cz/students/428 <br>
metoda: PUT<br>

Tělo requestu:
```json
{
    "lastName": "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
}
```

Postman vrací:
```json
{
    "id": 428,
    "firstName": "",
    "lastName": "ABCDEFGHIJKLMNOPQRSTUVWXYZ",
    "email": "",
    "isEuCitizen": false,
    "numberOfFailedStudies": 0
}
```
Status Code: 200 <br>

Je otázkou, zda neošetřit tuto situaci, když ne všchny atributry budou zadané<br><br>

## Testování chybně zadaného těla requestu:

Vyplníme Bearer token.<br><br>
url: https://test-app.engeto.cz/students <br>
metoda: PUT<br>

Tělo requestu:
```json
{
    "klic": "hodnota"
}
```

Postman vrací:
```json
{
    "detail": "body: Value error, At least one field must be provided for update",
    "code": "VALIDATION_ERROR"
}
```
Status Code: 422 <br>

Zde je rozdílné chování oproti metodě POST<br><br>


# Negativní testy - DELETE

## Testování neexistujícího záznamu:

url: https://test-app.engeto.cz/students/750 <br>
metoda: GET<br>

Pro testovanou metodu DELETE, vrací:
```json
{
    "detail": "Chyba, nelze najit studenta",
    "code": "NOT_FOUND"
}
```

Status Code: <br>
500 Internal Server Error
The server has encountered a situation it does not know how to handle. <br><br>

Měl by však vracet Status Code:<br>
404 Not Found<br><br>

## Testování nevyplněného Tokenu:

Nevyplníme Bearer token <br>
url: https://test-app.engeto.cz/students/1 <br>
metoda: DELETE<br>


Pro testovanou metodu DELETE, vrací:
```json
{
    "detail": "Not authenticated",
    "code": "FORBIDDEN"
}
```

Status Code: 403

Měl by vracet status Code 401 - Unauthorized <br><br>


## Testování špatně zadané url:

Vyplníme Bearer token.<br><br>
Vyplníme url, chybně: <br>
url: https://test-app.engeto.cz/students <br>
metoda: DELETE<br>

Postman vrací:
```json
{
    "detail": "Method Not Allowed",
    "code": "UNEXPECTED_ERROR"
}
```

Status Code:<br>
405 - Method Not Allowed<br>
Use of the request method is not allowed on the resource.
<br><br>


## Testování chybně zadaného těla requestu:

Zadané tělo requestu v metodě GET nemá vliv na její funkci. <br><br>





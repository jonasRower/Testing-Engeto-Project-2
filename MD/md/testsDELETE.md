# Testy DELETE

## Odebrání záznamu
Smažeme záznam id = 476

metoda DELETE<br>
url: https://test-app.engeto.cz/students/476 <br>

Postman vrací: <br>
```json
{
    "message": "Student deleted successfully"
}
```

Status Code: <br>
200 OK <br>
Request successful. The server has responded as required.

Prověříme záznam v DBeveru:

```SQL
SELECT * FROM students WHERE id = 476
```
DBeaver vrací:

| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 476   | (){}      | (){}    | (){}  | False   |  0                         |

Záznam odebrán nebyl.<br><br>


## Testování neexistujícího záznamu:

url: https://test-app.engeto.cz/students/0 <br>
metoda: DELETE<br>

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


## Opakované smazání:

Vzhledem k chybě [bug 28](https://github.com/jonasRower/Testing-Engeto-Project-2/blob/main/MD/tests/scenarios/28.md) nelze testovat, nicméně, druhé volání by mělo vracet Status Code : 404 - Not Found

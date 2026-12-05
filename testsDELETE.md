# Testy DELETE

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
SELECT * FROM students WHERE id = 428
```
DBeaver vrací:

| id    | first_name  | last_name  | email  | is_eu_citizen  |  number_of_failed_studies  |  
| ----- | ----------  | ---------  | -----  | -------------  |  ------------------------  |
| 476   | (){}      | (){}    | (){}  | False   |  0                         |

Záznam odebrán nebyl


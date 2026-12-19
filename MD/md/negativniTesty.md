# Negativní testy

## Testování nevyplněného Tokenu.

Nevyplníme Bearer token

Pro všechny testované metody GET, POST, PUT, DELETE, vrací:
```json
{
    "detail": "Not authenticated",
    "code": "FORBIDDEN"
}
```

Status Code: 403

Měl by vracet status Code 401 - Unauthorized

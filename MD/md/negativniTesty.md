# Negativní testy

# Negativní testy - GET

## Testování nevyplněného Tokenu.

Nevyplníme Bearer token

Pro testovanou metodu GET, vrací:
```json
{
    "detail": "Not authenticated",
    "code": "FORBIDDEN"
}
```

Status Code: 403

Měl by vracet status Code 401 - Unauthorized

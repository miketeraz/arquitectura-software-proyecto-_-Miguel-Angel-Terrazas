# Documentación API REST

## Base URL
https://api.sistema.com/v1

## Autenticación
Token JWT en el header Authorization.

---

## Endpoints

### Crear usuario
POST /users

Request:

{
  "name": "Juan",
  "email": "juan@email.com"
}

Response:

{
  "id": 1,
  "name": "Juan",
  "email": "juan@email.com"
}

---

### Obtener usuarios
GET /users

Response:

[
  {
    "id": 1,
    "name": "Juan"
  }
]

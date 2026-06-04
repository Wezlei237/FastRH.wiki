# Implementação Postman — Recuperação de Senha

## Endpoint

POST http://localhost:8080/recuperar-senha

---

# Caso de Teste — Email válido

## Body

```json id="ac1"
{
  "email": "usuario@fastrh.com"
}
```

---

# Tests

```javascript id="ac2"
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

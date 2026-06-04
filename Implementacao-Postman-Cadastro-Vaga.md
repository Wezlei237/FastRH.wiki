# Implementação Postman — Cadastro de Vaga

## Endpoint

POST http://localhost:8080/vaga

---

# Caso de Teste

## Body

```json id="af1"
{
  "titulo": "Desenvolvedor Backend",
  "descricao": "Vaga Java"
}
```

---

# Tests

```javascript id="af2"
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
```

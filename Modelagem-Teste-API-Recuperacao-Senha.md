## Modelagem de Teste de API — Recuperação de Senha

### Endpoint

`POST /recuperar-senha`

### Técnica Utilizada

Particionamento de Equivalência

### Partições de Equivalência

| Índice | Partição | Resultado Esperado |
|---------|-----------|-------------------|
| P1 | Email inválido | Retornar erro |
| P2 | Usuário inexistente | Usuário não encontrado |
| P3 | Email válido | Link enviado |

### Casos de Teste

#### CT01 — Email inválido

**Entrada:**

```json
{
  "email": "usuarioemail.com"
}
```

**Resultado esperado:**

- Email inválido.

---

#### CT02 — Usuário inexistente

**Entrada:**

```json
{
  "email": "naocadastrado@fastrh.com"
}
```

**Resultado esperado:**

- Usuário não encontrado.

---

#### CT03 — Email válido

**Entrada:**

```json
{
  "email": "usuario@fastrh.com"
}
```

**Resultado esperado:**

- Link enviado com sucesso.
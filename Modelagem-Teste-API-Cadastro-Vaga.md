## Modelagem de Teste de API — Cadastro de Vaga

### Endpoint

`POST /vaga`

### Técnica Utilizada

Análise de Valor de Borda

### Valores de Borda

| Índice | Entrada | Resultado Esperado |
|---------|----------|-------------------|
| VB1 | 2 caracteres | Erro |
| VB2 | 3 caracteres | Sucesso |
| VB3 | 100 caracteres | Sucesso |
| VB4 | 101 caracteres | Erro |

### Casos de Teste

#### CT01 — Título inválido

**Entrada:**

```json
{
  "titulo": "TI",
  "descricao": "Vaga backend"
}
```

**Resultado esperado:**

- Título inválido.

---

#### CT02 — Cadastro válido

**Entrada:**

```json
{
  "titulo": "Desenvolvedor Backend",
  "descricao": "Vaga Java"
}
```

**Resultado esperado:**

- Vaga cadastrada com sucesso.
```
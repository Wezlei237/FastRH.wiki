## Modelagem de Teste UI — Cadastro de Vaga

### Técnica Utilizada

Análise de Valor de Borda

### Valores de Borda

| Entrada | Resultado Esperado |
|----------|-------------------|
| 2 caracteres | Erro |
| 3 caracteres | Sucesso |

### Casos de Teste

#### CT01 — Título com 2 caracteres

| Campo | Valor |
|---------|---------|
| Título | TI |

**Resultado esperado:**

- O sistema deve exibir mensagem de erro informando que o título não atende ao tamanho mínimo.

---

#### CT02 — Título com 3 caracteres

| Campo | Valor |
|---------|---------|
| Título | TIC |

**Resultado esperado:**

- O sistema deve permitir o cadastro da vaga com sucesso.
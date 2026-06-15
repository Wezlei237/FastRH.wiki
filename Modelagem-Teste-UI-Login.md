## Modelagem de Teste de Interface — Login

### Técnica Utilizada

Particionamento de Equivalência

### Partições de Equivalência

| Partição | Resultado Esperado |
|-----------|-------------------|
| Login válido | Sucesso |
| Login inválido | Erro |

### Casos de Teste

#### CT01 — Login válido

| Campo | Valor |
|---------|---------|
| Email | usuario@fastrh.com |
| Senha | 123456 |

**Resultado esperado:**

- O sistema deve autenticar o usuário com sucesso.
- O usuário deve ser redirecionado para a página inicial.

---

#### CT02 — Login inválido

| Campo | Valor |
|---------|---------|
| Email | usuario@fastrh.com |
| Senha | senhaIncorreta |

**Resultado esperado:**

- O sistema deve exibir mensagem de erro informando credenciais inválidas.
- O usuário deve permanecer na tela de login.
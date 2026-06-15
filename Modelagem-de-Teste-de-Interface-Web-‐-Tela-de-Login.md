## Interface

Tela de Login

## Técnica Utilizada

Tabela de Decisão

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|------|------|------|------|
| R1 - Email preenchido | S | N | S | S |
| R2 - Senha preenchida | S | S | N | S |
| R3 - Credenciais válidas | S | N | N | N |
| **Resultado esperado** | Login realizado | Email obrigatório | Senha obrigatória | Credenciais inválidas |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 - Login com dados válidos

| Campo | Valor |
|---------|---------|
| Email | usuario@fastrh.com |
| Senha | 123456 |

**Resultado esperado:**
- Login realizado com sucesso.

---

### CT02 - Validação de email obrigatório

| Campo | Valor |
|---------|---------|
| Email | (vazio) |
| Senha | 123456 |

**Resultado esperado:**
- Email obrigatório.

---

### CT03 - Validação de senha obrigatória

| Campo | Valor |
|---------|---------|
| Email | usuario@fastrh.com |
| Senha | (vazio) |

**Resultado esperado:**
- Senha obrigatória.

---

### CT04 - Validação de credenciais inválidas

| Campo | Valor |
|---------|---------|
| Email | usuario@fastrh.com |
| Senha | senhaErrada |

**Resultado esperado:**
- Credenciais inválidas.
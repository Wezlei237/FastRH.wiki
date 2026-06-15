## Interface

Tela de Cadastro de Usuário

## Técnica Utilizada

Tabela de Decisão

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|------------------|------|------|------|------|------|
| R1 - Nome preenchido | S | N | S | S | S |
| R2 - Email válido | S | S | N | S | S |
| R3 - Senha preenchida | S | S | S | N | S |
| R4 - Confirmação igual à senha | S | S | S | S | N |
| **Resultado esperado** | Cadastro realizado | Nome obrigatório | Email inválido | Senha obrigatória | Senhas diferentes |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 - Cadastro com dados válidos

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 12345678 |
| Confirmar Senha | 12345678 |

**Resultado esperado:**
- Cadastro realizado com sucesso.

---

### CT02 - Validação de nome obrigatório

| Campo | Valor |
|---------|---------|
| Nome | (vazio) |
| Email | joao@email.com |
| Senha | 12345678 |
| Confirmar Senha | 12345678 |

**Resultado esperado:**
- Nome obrigatório.

---

### CT03 - Validação de email inválido

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joaoemail.com |
| Senha | 12345678 |
| Confirmar Senha | 12345678 |

**Resultado esperado:**
- Email inválido.

---

### CT04 - Validação de senha obrigatória

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | (vazio) |
| Confirmar Senha | (vazio) |

**Resultado esperado:**
- Senha obrigatória.

---

### CT05 - Validação de confirmação de senha

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 12345678 |
| Confirmar Senha | 87654321 |

**Resultado esperado:**
- Senhas diferentes.
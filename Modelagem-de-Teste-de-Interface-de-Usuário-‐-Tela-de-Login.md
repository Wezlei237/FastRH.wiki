## Tela

Login de Usuário

## Técnica Utilizada

Particionamento de Equivalência

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---------|-----------|------------|-------------------|
| P1 | Campos vazios | Usuário não preenche email e senha | Exibir mensagem de campos obrigatórios |
| P2 | Credenciais inválidas | Email ou senha incorretos | Exibir mensagem de erro de autenticação |
| P3 | Credenciais válidas | Email e senha corretos | Redirecionar para a página inicial |

## Casos de Teste

### CT01 - Campos vazios

**Passos:**
1. Acessar a tela de login.
2. Deixar os campos email e senha vazios.
3. Clicar no botão **"Entrar"**.

**Resultado esperado:**
- O sistema deve exibir mensagem informando que os campos são obrigatórios.

---

### CT02 - Credenciais inválidas

**Passos:**
1. Acessar a tela de login.
2. Informar um email válido.
3. Informar uma senha incorreta.
4. Clicar no botão **"Entrar"**.

**Resultado esperado:**
- O sistema deve exibir mensagem de credenciais inválidas.

---

### CT03 - Credenciais válidas

**Passos:**
1. Acessar a tela de login.
2. Informar um email válido.
3. Informar uma senha correta.
4. Clicar no botão **"Entrar"**.

**Resultado esperado:**
- O sistema deve autenticar o usuário.
- O sistema deve redirecionar o usuário para a página inicial.
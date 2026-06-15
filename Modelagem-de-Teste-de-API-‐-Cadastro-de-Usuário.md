## Endpoint

`POST /cadastro`

## Técnica Utilizada

Particionamento de Equivalência

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---------|-----------|------------|-------------------|
| P1 | Email inválido | Email em formato incorreto | Email inválido |
| P2 | Senha inválida | Senha abaixo do tamanho mínimo permitido | Senha inválida |
| P3 | Dados válidos | Email e senha válidos | Usuário cadastrado com sucesso |

## Casos de Teste

### CT01 - Partição P1: Email inválido

**Entrada:**

```json
{
  "email": "usuariofastrh.com",
  "senha": "12345678"
}
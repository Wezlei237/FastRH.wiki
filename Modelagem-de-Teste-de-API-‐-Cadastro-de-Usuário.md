Endpoint

POST /cadastro

Técnica Utilizada

Particionamento de Equivalência

Partições de Equivalência

Índice | Partição | Descrição | Resultado Esperado
P1 | Email inválido | Email em formato incorreto | Email inválido
P2 | Senha inválida | Senha abaixo do tamanho mínimo permitido | Senha inválida
P3 | Dados válidos | Email e senha válidos | Usuário cadastrado com sucesso

Casos de Teste

CT01 - Partição P1: Email inválido

{
"email": "usuariofastrh.com",
"senha": "12345678"
}

Resultado esperado:

Email inválido

CT02 - Partição P2: Senha inválida

{
"email": "[[usuario@fastrh.com](mailto:usuario@fastrh.com)](mailto:usuario@fastrh.com)",
"senha": "123"
}

Resultado esperado:

Senha inválida

CT03 - Partição P3: Dados válidos

{
"email": "[[usuario@fastrh.com](mailto:usuario@fastrh.com)](mailto:usuario@fastrh.com)",
"senha": "12345678"
}

Resultado esperado:

Usuário cadastrado com sucesso
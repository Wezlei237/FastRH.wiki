Endpoint

POST /login

Técnica Utilizada

Particionamento de Equivalência

Partições de Equivalência

Índice | Partição | Descrição | Resultado Esperado
P1 | Email inválido | Email em formato incorreto | Email inválido
P2 | Senha incorreta | Senha diferente da cadastrada | Credenciais inválidas
P3 | Credenciais válidas | Email e senha corretos | Login realizado com sucesso

Casos de Teste

CT01 - Partição P1: Email inválido

{
"email": "usuariofastrh.com",
"senha": "123456"
}

Resultado esperado:

Email inválido

CT02 - Partição P2: Senha incorreta

{
"email": "[[usuario@fastrh.com](mailto:usuario@fastrh.com)](mailto:usuario@fastrh.com)",
"senha": "senhaErrada"
}

Resultado esperado:

Credenciais inválidas

CT03 - Partição P3: Credenciais válidas

{
"email": "[[usuario@fastrh.com](mailto:usuario@fastrh.com)](mailto:usuario@fastrh.com)",
"senha": "123456"
}

Resultado esperado:

Login realizado com sucesso
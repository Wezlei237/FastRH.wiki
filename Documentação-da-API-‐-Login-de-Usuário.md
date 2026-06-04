
Endpoint

POST /login

Descrição

Responsável por autenticar usuários cadastrados no sistema FastRH, permitindo o acesso às funcionalidades da plataforma.

Requisição

Headers

Content-Type: application/json

Body

{
"email": "string",
"senha": "string"
}

Exemplo de Requisição

{
"email": "[[usuario@fastrh.com](mailto:usuario@fastrh.com)](mailto:usuario@fastrh.com)",
"senha": "123456"
}

Respostas

200 - Login realizado com sucesso

{
"status": "sucesso",
"mensagem": "Login realizado com sucesso",
"token": "jwt_token_exemplo"
}

400 - Email inválido

{
"status": "erro",
"mensagem": "Email inválido"
}

401 - Credenciais inválidas

{
"status": "erro",
"mensagem": "Credenciais inválidas"
}

Campos da Requisição

Campo | Tipo | Obrigatório | Descrição
email | String | Sim | Endereço de email do usuário
senha | String | Sim | Senha cadastrada do usuário

Observações

* O campo email deve estar em um formato válido.
* O usuário deve estar previamente cadastrado no sistema.
* Em caso de sucesso, a API retorna um token de autenticação para utilização nas demais requisições protegidas.
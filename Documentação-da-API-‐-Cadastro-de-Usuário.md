Endpoint

POST /cadastro

Descrição

Responsável pelo cadastro de novos usuários no sistema FastRH.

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
"senha": "12345678"
}

Respostas

201 - Usuário cadastrado com sucesso

{
"status": "sucesso",
"mensagem": "Usuário cadastrado com sucesso"
}

400 - Email inválido

{
"status": "erro",
"mensagem": "Email inválido"
}

400 - Senha inválida

{
"status": "erro",
"mensagem": "Senha inválida"
}

Campos da Requisição

Campo | Tipo | Obrigatório | Descrição
email | String | Sim | Endereço de email do usuário
senha | String | Sim | Senha de acesso do usuário

Observações

* O email deve possuir formato válido.
* A senha deve atender aos requisitos mínimos definidos pelo sistema.
* Não é permitido cadastrar usuários com dados inválidos.
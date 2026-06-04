Objetivo

Validar o funcionamento do endpoint POST /cadastro através de testes automatizados no Postman.

Ferramenta Utilizada
Postman
Coleção de testes da API
Casos de Teste Implementados
CT01 – Nome abaixo do limite mínimo

Requisição:

{
  "nome": "A",
  "email": "usuario@fastrh.com",
  "senha": "12345678"
}

Validação:

pm.test("Status Code é 400", function () {
    pm.response.to.have.status(400);
});
CT02 – Senha abaixo do limite mínimo

Requisição:

{
  "nome": "Usuario Teste",
  "email": "usuario@fastrh.com",
  "senha": "1234567"
}

Validação:

pm.test("Status Code é 400", function () {
    pm.response.to.have.status(400);
});
CT03 – Cadastro válido

Requisição:

{
  "nome": "Usuario Teste",
  "email": "usuario@fastrh.com",
  "senha": "12345678"
}

Validação:

pm.test("Status Code é 201", function () {
    pm.response.to.have.status(201);
});
Arquivos Relacionados
Collection Postman: postman/CadastroCollection.json
Ambiente Postman: postman/Ambiente.json
Evidência

Os testes foram executados utilizando a Collection do Postman e validam os cenários definidos na modelagem de testes.
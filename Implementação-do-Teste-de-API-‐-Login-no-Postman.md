Endpoint Testado

POST /login

Ferramenta Utilizada

Postman

URL da Requisição

http://localhost:8080/login

Configuração da Requisição

Método: POST

Headers

Content-Type: application/json

Caso de Teste 01 - Login realizado com sucesso

Body

{
"email": "[[usuario@fastrh.com](mailto:usuario@fastrh.com)](mailto:usuario@fastrh.com)",
"senha": "123456"
}

Script de Teste

pm.test("Status code deve ser 200", function () {
pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
var json = pm.response.json();
pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
});

Caso de Teste 02 - Email inválido

Body

{
"email": "usuariofastrh.com",
"senha": "123456"
}

Script de Teste

pm.test("Status code deve ser 400", function () {
pm.response.to.have.status(400);
});

pm.test("Mensagem de email inválido", function () {
var json = pm.response.json();
pm.expect(json.mensagem).to.eql("Email inválido");
});

Caso de Teste 03 - Credenciais inválidas

Body

{
"email": "[[usuario@fastrh.com](mailto:usuario@fastrh.com)](mailto:usuario@fastrh.com)",
"senha": "senhaErrada"
}

Script de Teste

pm.test("Status code deve ser 401", function () {
pm.response.to.have.status(401);
});

pm.test("Mensagem de credenciais inválidas", function () {
var json = pm.response.json();
pm.expect(json.mensagem).to.eql("Credenciais inválidas");
});
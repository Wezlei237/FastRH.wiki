Endpoint Testado

POST /login

Ambiente de Testes

Ferramenta: Postman

Ambiente: Localhost

Base URL: http://localhost:8080/

Data de Execução: DD/MM/AAAA

Casos de Teste Executados

CT01 - Login com credenciais válidas

Resultado esperado:

Status 200

Mensagem: "Login realizado com sucesso"

Resultado obtido:

Status 200

Mensagem: "Login realizado com sucesso"

Status do teste:

Aprovado

Evidência

{
"status": "sucesso",
"mensagem": "Login realizado com sucesso",
"token": "jwt_token_exemplo"
}

CT02 - Email inválido

Resultado esperado:

Status 400

Mensagem: "Email inválido"

Resultado obtido:

Status 400

Mensagem: "Email inválido"

Status do teste:

Aprovado

Evidência

{
"status": "erro",
"mensagem": "Email inválido"
}

CT03 - Credenciais inválidas

Resultado esperado:

Status 401

Mensagem: "Credenciais inválidas"

Resultado obtido:

Status 401

Mensagem: "Credenciais inválidas"

Status do teste:

Aprovado

Evidência

{
"status": "erro",
"mensagem": "Credenciais inválidas"
}

Resumo dos Resultados

Total de testes: 3

Aprovados: 3

Reprovados: 0

Conclusão

Os testes executados apresentaram os resultados esperados para o endpoint de login. Não foram identificadas falhas durante a execução dos casos de teste.
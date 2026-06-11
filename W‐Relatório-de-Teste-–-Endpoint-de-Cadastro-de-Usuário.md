<html>
<body>
<!--StartFragment--><h2><span>Informações Gerais</span></h2><p class="isSelectedEnd"><strong><span>Endpoint Testado:</span></strong><span> POST /cadastro</span></p><p class="isSelectedEnd"><strong><span>Técnica de Teste:</span></strong><span> Análise de Valor Limite</span></p><p class="isSelectedEnd"><strong><span>Ferramenta Utilizada:</span></strong><span> Postman</span></p><p class="isSelectedEnd"><strong><span>Data da Execução:</span></strong><span> 04/06/2026</span></p><h2><span>Casos de Teste Executados</span></h2>
ID | Descrição | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | -- | --
CT01 | Nome abaixo do limite mínimo | Retornar erro | Retornou erro | Aprovado
CT02 | Senha abaixo do limite mínimo | Retornar erro | Retornou erro | Aprovado
CT03 | Cadastro válido | Usuário cadastrado com sucesso | Usuário cadastrado com sucesso | Aprovado
CT04 | Senha no limite mínimo | Usuário cadastrado com sucesso | Usuário cadastrado com sucesso | Aprovado

<h2><span>Evidências</span></h2><h3><span>CT01</span></h3><p class="isSelectedEnd"><span>Requisição:</span></p><pre dir="ltr"><code dir="ltr"><span>{
  "nome": "A",
  "email": "usuario@fastrh.com",
  "senha": "12345678"
}</span></code></pre><p class="isSelectedEnd"><span>Resposta:</span></p><pre dir="ltr"><code dir="ltr"><span>{
  "erro": "Nome deve possuir pelo menos 2 caracteres"
}</span></code></pre><h3><span>CT02</span></h3><p class="isSelectedEnd"><span>Requisição:</span></p><pre dir="ltr"><code dir="ltr"><span>{
  "nome": "Usuario Teste",
  "email": "usuario@fastrh.com",
  "senha": "1234567"
}</span></code></pre><p class="isSelectedEnd"><span>Resposta:</span></p><pre dir="ltr"><code dir="ltr"><span>{
  "erro": "Senha deve possuir no mínimo 8 caracteres"
}</span></code></pre><h3><span>CT03</span></h3><p class="isSelectedEnd"><span>Requisição:</span></p><pre dir="ltr"><code dir="ltr"><span>{
  "nome": "Usuario Teste",
  "email": "usuario@fastrh.com",
  "senha": "12345678"
}</span></code></pre><p class="isSelectedEnd"><span>Resposta:</span></p><pre dir="ltr"><code dir="ltr"><span>{
  "mensagem": "Usuário cadastrado com sucesso"
}</span></code></pre><h2><span>Conclusão</span></h2><p><span>Os testes executados apresentaram os resultados esperados para todos os cenários definidos na modelagem de testes. Não foram identificadas falhas durante a execução.</span></p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2><span>Endpoint</span></h2><p class="isSelectedEnd"><span>POST /cadastro</span></p><h2><span>Técnica Utilizada</span></h2><p class="isSelectedEnd"><span>Análise de Valor Limite</span></p><h2><span>Valores de Limite</span></h2>
Índice | Cenário | Resultado Esperado
-- | -- | --
VL1 | Nome com 1 caractere | Retornar erro
VL2 | Senha com 7 caracteres | Retornar erro
VL3 | Senha com 8 caracteres | Cadastro realizado
VL4 | Senha com mais de 20 caracteres | Cadastro realizado

<h2><span>Casos de Teste</span></h2><h3><span>CT01 — Nome abaixo do limite mínimo</span></h3><pre dir="ltr"><code dir="ltr"><span>{
  "nome": "A",
  "email": "usuario@fastrh.com",
  "senha": "12345678"
}</span></code></pre><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Nome deve possuir pelo menos 2 caracteres.</span></p><h3><span>CT02 — Senha abaixo do limite mínimo</span></h3><pre dir="ltr"><code dir="ltr"><span>{
  "nome": "Usuario Teste",
  "email": "usuario@fastrh.com",
  "senha": "1234567"
}</span></code></pre><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Senha deve possuir no mínimo 8 caracteres.</span></p><h3><span>CT03 — Senha no limite mínimo permitido</span></h3><pre dir="ltr"><code dir="ltr"><span>{
  "nome": "Usuario Teste",
  "email": "usuario@fastrh.com",
  "senha": "12345678"
}</span></code></pre><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Usuário cadastrado com sucesso.</span></p><h3><span>CT04 — Senha acima do limite mínimo</span></h3><pre dir="ltr"><code dir="ltr"><span>{
  "nome": "Usuario Teste",
  "email": "usuario@fastrh.com",
  "senha": "12345678901234567890"
}</span></code></pre><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p><span>Usuário cadastrado com sucesso.</span></p><!--EndFragment-->
</body>
</html>
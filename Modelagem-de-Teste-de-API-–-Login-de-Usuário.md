<html>
<body>
<!--StartFragment-->
<h2><span>Endpoint</span></h2>
<p class="isSelectedEnd"><span>POST /login</span></p>
<h2><span>Técnica Utilizada</span></h2>
<p class="isSelectedEnd">
<span>Particionamento de Equivalência</span>
</p>
<h2><span>Partições de Equivalência</span></h2>

<table border="1">
    <thead>
        <tr>
            <th>Índice</th>
            <th>Partição</th>
            <th>Resultado Esperado</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>P1</td>
            <td>E-mail inválido</td>
            <td>Retornar erro de validação</td>
        </tr>
        <tr>
            <td>P2</td>
            <td>E-mail válido e senha incorreta</td>
            <td>Credenciais inválidas</td>
        </tr>
        <tr>
            <td>P3</td>
            <td>E-mail inexistente</td>
            <td>Usuário não encontrado</td>
        </tr>
        <tr>
            <td>P4</td>
            <td>E-mail e senha válidos</td>
            <td>Login realizado com sucesso</td>
        </tr>
    </tbody>
</table>

<h2><span>Casos de Teste</span></h2><h3><span>CT01 – E-mail inválido</span></h3><pre dir="ltr"><code dir="ltr"><span>{
  "email": "usuarioteste.com",
  "senha": "12345678"
}</span></code></pre><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Mensagem de e-mail inválido.</span></p><h3><span>CT02 – Senha incorreta</span></h3><pre dir="ltr"><code dir="ltr"><span>{
  "email": "usuario@fastrh.com",
  "senha": "senhaerrada"
}</span></code></pre><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Mensagem de credenciais inválidas.</span></p><h3><span>CT03 – Usuário inexistente</span></h3><pre dir="ltr"><code dir="ltr"><span>{
  "email": "naocadastrado@fastrh.com",
  "senha": "12345678"
}</span></code></pre><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Mensagem de usuário não encontrado.</span></p><h3><span>CT04 – Login válido</span></h3><pre dir="ltr"><code dir="ltr"><span>{
  "email": "usuario@fastrh.com",
  "senha": "12345678"
}</span></code></pre><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p><span>Login realizado com sucesso e retorno do token de autenticação.</span></p><!--EndFragment-->
</body>
</html>
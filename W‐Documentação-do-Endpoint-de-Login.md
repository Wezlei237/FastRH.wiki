<html>
<body>
<!--StartFragment-->
<h2><span>Endpoint</span></h2>
<p class="isSelectedEnd"><span>POST /login</span></p>
<h2><span>Descrição</span></h2>
<p class="isSelectedEnd"><span>Este endpoint é responsável por autenticar usuários cadastrados no sistema, validando suas credenciais e permitindo o acesso às funcionalidades protegidas.</span></p>
<h2><span>Parâmetros da Requisição</span></h2>

<table border="1">
    <thead>
        <tr>
            <th>Campo</th>
            <th>Tipo</th>
            <th>Obrigatório</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>email</td>
            <td>String</td>
            <td>Sim</td>
            <td>E-mail do usuário</td>
        </tr>
        <tr>
            <td>senha</td>
            <td>String</td>
            <td>Sim</td>
            <td>Senha cadastrada</td>
        </tr>
    </tbody>
</table>

<h2><span>Exemplo de Requisição</span></h2><pre dir="ltr"><code dir="ltr"><span>{
  "email": "usuario@fastrh.com",
  "senha": "12345678"
}</span></code></pre><h2><span>Resposta de Sucesso</span></h2><pre dir="ltr"><code dir="ltr"><span>{
  "mensagem": "Login realizado com sucesso",
  "token": "jwt_token_exemplo"
}</span></code></pre><h2><span>Possíveis Erros</span></h2><h3><span>Credenciais Inválidas</span></h3><pre dir="ltr"><code dir="ltr"><span>{
  "erro": "E-mail ou senha inválidos"
}</span></code></pre><h3><span>Usuário Não Encontrado</span></h3><pre dir="ltr"><code dir="ltr"><span>{
  "erro": "Usuário não encontrado"
}</span></code></pre><h2><span>Casos Testados</span></h2><ul data-spread="false"><li><span>E-mail em formato inválido.</span></li><li><span>Usuário inexistente.</span></li><li><span>Senha incorreta.</span></li><li><span>Login com credenciais válidas.</span></li></ul><!--EndFragment-->
</body>
</html>
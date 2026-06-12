<html>
<body>
<!--StartFragment--><h2><span>Endpoint</span></h2><p class="isSelectedEnd"><strong><span>POST /cadastro</span></strong></p><h2><span>Descrição</span></h2><p class="isSelectedEnd"><span>Este endpoint é responsável por realizar o cadastro de novos usuários no sistema.</span></p><h2><span>Parâmetros da Requisição</span></h2>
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
            <td>nome</td>
            <td>String</td>
            <td>Sim</td>
            <td>Nome completo do usuário</td>
        </tr>
        <tr>
            <td>email</td>
            <td>String</td>
            <td>Sim</td>
            <td>E-mail válido do usuário</td>
        </tr>
        <tr>
            <td>senha</td>
            <td>String</td>
            <td>Sim</td>
            <td>Senha de acesso</td>
        </tr>
    </tbody>
</table>

<h2><span>Exemplo de Requisição</span></h2><pre dir="ltr"><code dir="ltr"><span>{
  "nome": "Usuario Teste",
  "email": "usuario@fastrh.com",
  "senha": "12345678"
}</span></code></pre><h2><span>Respostas Esperadas</span></h2><h3><span>Sucesso (201)</span></h3><pre dir="ltr"><code dir="ltr"><span>{
  "mensagem": "Usuário cadastrado com sucesso"
}</span></code></pre><h3><span>Erro de Validação (400)</span></h3><pre dir="ltr"><code dir="ltr"><span>{
  "erro": "Senha deve possuir no mínimo 8 caracteres"
}</span></code></pre><h2><span>Casos Testados</span></h2><ul data-spread="false"><li><span>Cadastro com dados válidos.</span></li><li><span>Cadastro com senha abaixo do limite mínimo.</span></li><li><span>Cadastro com nome abaixo do limite permitido.</span></li><li><span>Cadastro com senha no valor limite mínimo.</span></li></ul><!--EndFragment-->
</body>
</html>
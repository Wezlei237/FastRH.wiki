<html>
<body>
<!--StartFragment--><h2><span>Funcionalidade Testada</span></h2><p class="isSelectedEnd"><span>Tela de Login do Sistema</span></p><h2><span>Técnica Utilizada</span></h2><p class="isSelectedEnd"><span>Particionamento de Equivalência</span></p><h2><span>Partições de Equivalência</span></h2>
<table border="1">
    <thead>
        <tr>
            <th>Índice</th>
            <th>Condição</th>
            <th>Resultado Esperado</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>P1</td>
            <td>Campos vazios</td>
            <td>Exibir mensagem de erro</td>
        </tr>
        <tr>
            <td>P2</td>
            <td>E-mail inválido</td>
            <td>Exibir mensagem de e-mail inválido</td>
        </tr>
        <tr>
            <td>P3</td>
            <td>E-mail válido e senha incorreta</td>
            <td>Exibir mensagem de credenciais inválidas</td>
        </tr>
        <tr>
            <td>P4</td>
            <td>E-mail e senha válidos</td>
            <td>Realizar login com sucesso</td>
        </tr>
    </tbody>
</table>

<h2><span>Casos de Teste</span></h2><h3><span>CT01 – Campos vazios</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>E-mail: vazio</span></li><li><span>Senha: vazia</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Sistema deve solicitar o preenchimento dos campos obrigatórios.</span></p><h3><span>CT02 – E-mail inválido</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>E-mail: usuario.com</span></li><li><span>Senha: 12345678</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Sistema deve exibir mensagem informando que o e-mail é inválido.</span></p><h3><span>CT03 – Senha incorreta</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li><li><span>Senha: senhaerrada</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Sistema deve exibir mensagem de credenciais inválidas.</span></p><h3><span>CT04 – Login válido</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li><li><span>Senha: 12345678</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p><span>Sistema deve autenticar o usuário e redirecioná-lo para a página inicial.</span></p><!--EndFragment-->
</body>
</html>Funcionalidade Testada

Tela de Login do Sistema

Técnica Utilizada

Particionamento de Equivalência

<h3>Partições de Equivalência</h3>

<table border="1">
    <thead>
        <tr>
            <th>Índice</th>
            <th>Condição</th>
            <th>Resultado Esperado</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>P1</td>
            <td>Campos vazios</td>
            <td>Exibir mensagem de erro</td>
        </tr>
        <tr>
            <td>P2</td>
            <td>E-mail inválido</td>
            <td>Exibir mensagem de e-mail inválido</td>
        </tr>
        <tr>
            <td>P3</td>
            <td>E-mail válido e senha incorreta</td>
            <td>Exibir mensagem de credenciais inválidas</td>
        </tr>
        <tr>
            <td>P4</td>
            <td>E-mail e senha válidos</td>
            <td>Realizar login com sucesso</td>
        </tr>
    </tbody>
</table>
Casos de Teste
CT01 – Campos vazios

Entrada:

E-mail: vazio
Senha: vazia

Resultado esperado:

Sistema deve solicitar o preenchimento dos campos obrigatórios.

CT02 – E-mail inválido

Entrada:

E-mail: usuario.com
Senha: 12345678

Resultado esperado:

Sistema deve exibir mensagem informando que o e-mail é inválido.

CT03 – Senha incorreta

Entrada:

E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)
Senha: senhaerrada

Resultado esperado:

Sistema deve exibir mensagem de credenciais inválidas.

CT04 – Login válido

Entrada:

E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)
Senha: 12345678

Resultado esperado:

Sistema deve autenticar o usuário e redirecioná-lo para a página inicial.
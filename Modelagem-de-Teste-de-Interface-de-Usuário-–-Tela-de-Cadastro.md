<html>
<body>
<!--StartFragment--><h2><span>Funcionalidade Testada</span></h2><p class="isSelectedEnd"><span>Tela de Cadastro de Usuário</span></p><h2><span>Técnica Utilizada</span></h2><p class="isSelectedEnd"><span>Análise de Valor Limite</span></p><h2><span>Valores de Limite</span></h2>
<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Campo</th>
            <th>Valor Testado</th>
            <th>Resultado Esperado</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>VL01</td>
            <td>Nome</td>
            <td>1 caractere</td>
            <td>Exibir erro</td>
        </tr>
        <tr>
            <td>VL02</td>
            <td>Nome</td>
            <td>2 caracteres</td>
            <td>Aceitar valor</td>
        </tr>
        <tr>
            <td>VL03</td>
            <td>Senha</td>
            <td>7 caracteres</td>
            <td>Exibir erro</td>
        </tr>
        <tr>
            <td>VL04</td>
            <td>Senha</td>
            <td>8 caracteres</td>
            <td>Aceitar valor</td>
        </tr>
    </tbody>
</table>

<h2><span>Casos de Teste</span></h2><h3><span>CT01 – Nome abaixo do limite</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>Nome: A</span></li><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li><li><span>Senha: 12345678</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Sistema deve informar que o nome possui quantidade insuficiente de caracteres.</span></p><h3><span>CT02 – Nome no limite mínimo</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>Nome: Ana</span></li><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li><li><span>Senha: 12345678</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Sistema deve permitir o cadastro.</span></p><h3><span>CT03 – Senha abaixo do limite</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>Nome: Ana Silva</span></li><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li><li><span>Senha: 1234567</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Sistema deve informar que a senha deve possuir no mínimo 8 caracteres.</span></p><h3><span>CT04 – Senha no limite mínimo</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>Nome: Ana Silva</span></li><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li><li><span>Senha: 12345678</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p><span>Sistema deve concluir o cadastro com sucesso.</span></p><!--EndFragment-->
</body>
</html>Funcionalidade Testada

Tela de Cadastro de Usuário

Técnica Utilizada

Análise de Valor Limite

Valores de Limite
<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Campo</th>
            <th>Valor Testado</th>
            <th>Resultado Esperado</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>VL01</td>
            <td>Nome</td>
            <td>1 caractere</td>
            <td>Exibir erro</td>
        </tr>
        <tr>
            <td>VL02</td>
            <td>Nome</td>
            <td>2 caracteres</td>
            <td>Aceitar valor</td>
        </tr>
        <tr>
            <td>VL03</td>
            <td>Senha</td>
            <td>7 caracteres</td>
            <td>Exibir erro</td>
        </tr>
        <tr>
            <td>VL04</td>
            <td>Senha</td>
            <td>8 caracteres</td>
            <td>Aceitar valor</td>
        </tr>
    </tbody>
</table>
Casos de Teste
CT01 – Nome abaixo do limite

Entrada:

Nome: A
E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)
Senha: 12345678

Resultado esperado:

Sistema deve informar que o nome possui quantidade insuficiente de caracteres.

CT02 – Nome no limite mínimo

Entrada:

Nome: Ana
E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)
Senha: 12345678

Resultado esperado:

Sistema deve permitir o cadastro.

CT03 – Senha abaixo do limite

Entrada:

Nome: Ana Silva
E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)
Senha: 1234567

Resultado esperado:

Sistema deve informar que a senha deve possuir no mínimo 8 caracteres.

CT04 – Senha no limite mínimo

Entrada:

Nome: Ana Silva
E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)
Senha: 12345678

Resultado esperado:

Sistema deve concluir o cadastro com sucesso.
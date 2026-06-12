<html>
<body>
<!--StartFragment--><h2><span>Funcionalidade Testada</span></h2><p class="isSelectedEnd"><span>Tela de Recuperação de Senha</span></p><h2><span>Técnica Utilizada</span></h2><p class="isSelectedEnd"><span>Particionamento de Equivalência</span></p><h2><span>Partições de Equivalência</span></h2>
<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Partição</th>
            <th>Resultado Esperado</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>P1</td>
            <td>Campo e-mail vazio</td>
            <td>Exibir mensagem de campo obrigatório</td>
        </tr>
        <tr>
            <td>P2</td>
            <td>E-mail em formato inválido</td>
            <td>Exibir mensagem de e-mail inválido</td>
        </tr>
        <tr>
            <td>P3</td>
            <td>E-mail não cadastrado</td>
            <td>Exibir mensagem de usuário não encontrado</td>
        </tr>
        <tr>
            <td>P4</td>
            <td>E-mail válido e cadastrado</td>
            <td>Enviar link de recuperação</td>
        </tr>
    </tbody>
</table>

<h2><span>Casos de Teste</span></h2><h3><span>CT01 – Campo vazio</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>E-mail: vazio</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Sistema deve solicitar o preenchimento do campo.</span></p><h3><span>CT02 – E-mail inválido</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>E-mail: usuarioemail.com</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Sistema deve exibir mensagem de e-mail inválido.</span></p><h3><span>CT03 – Usuário inexistente</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>E-mail: </span><a href="mailto:naocadastrado@fastrh.com"><span>naocadastrado@fastrh.com</span></a></li></ul><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p class="isSelectedEnd"><span>Sistema deve informar que o usuário não foi encontrado.</span></p><h3><span>CT04 – E-mail válido</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li></ul><p class="isSelectedEnd"><strong><span>Resultado esperado:</span></strong></p><p><span>Sistema deve informar que o link de recuperação foi enviado com sucesso.</span></p><!--EndFragment-->
</body>
</html>Funcionalidade Testada

Tela de Recuperação de Senha

Técnica Utilizada

Particionamento de Equivalência

Partições de Equivalência
<h3>Partições de Equivalência</h3>

<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Partição</th>
            <th>Resultado Esperado</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>P1</td>
            <td>Campo e-mail vazio</td>
            <td>Exibir mensagem de campo obrigatório</td>
        </tr>
        <tr>
            <td>P2</td>
            <td>E-mail em formato inválido</td>
            <td>Exibir mensagem de e-mail inválido</td>
        </tr>
        <tr>
            <td>P3</td>
            <td>E-mail não cadastrado</td>
            <td>Exibir mensagem de usuário não encontrado</td>
        </tr>
        <tr>
            <td>P4</td>
            <td>E-mail válido e cadastrado</td>
            <td>Enviar link de recuperação</td>
        </tr>
    </tbody>
</table>
Casos de Teste
CT01 – Campo vazio

Entrada:

E-mail: vazio

Resultado esperado:

Sistema deve solicitar o preenchimento do campo.

CT02 – E-mail inválido

Entrada:

E-mail: usuarioemail.com

Resultado esperado:

Sistema deve exibir mensagem de e-mail inválido.

CT03 – Usuário inexistente

Entrada:

E-mail: [naocadastrado@fastrh.com](mailto:naocadastrado@fastrh.com)

Resultado esperado:

Sistema deve informar que o usuário não foi encontrado.

CT04 – E-mail válido

Entrada:

E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)

Resultado esperado:

Sistema deve informar que o link de recuperação foi enviado com sucesso.
<html>
<body>
<!--StartFragment--><h2><span>Informações Gerais</span></h2><p class="isSelectedEnd"><strong><span>Funcionalidade Testada:</span></strong><span> Recuperação de Senha</span></p><p class="isSelectedEnd"><strong><span>Técnica Aplicada:</span></strong><span> Particionamento de Equivalência</span></p><p class="isSelectedEnd"><strong><span>Ferramenta de Automação:</span></strong><span> Cypress</span></p><p class="isSelectedEnd"><strong><span>Data da Execução:</span></strong><span> 04/06/2026</span></p><h2><span>Resumo da Execução</span></h2>
<h3>Casos de Teste Executados</h3>

<table border="1">
    <thead>
        <tr>
            <th>Caso de Teste</th>
            <th>Descrição</th>
            <th>Resultado Esperado</th>
            <th>Resultado Obtido</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>CT01</td>
            <td>Campo e-mail vazio</td>
            <td>Exibir mensagem de campo obrigatório</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT02</td>
            <td>E-mail inválido</td>
            <td>Exibir mensagem de e-mail inválido</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT03</td>
            <td>Usuário inexistente</td>
            <td>Exibir mensagem de usuário não encontrado</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT04</td>
            <td>E-mail válido</td>
            <td>Enviar link de recuperação</td>
            <td>Link enviado com sucesso</td>
            <td>Aprovado</td>
        </tr>
    </tbody>
</table>

<h2><span>Evidências dos Testes</span></h2><h3><span>CT01 – Campo E-mail Vazio</span></h3><p class="isSelectedEnd"><strong><span>Dados utilizados:</span></strong></p><ul data-spread="false"><li><span>E-mail: vazio</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado obtido:</span></strong></p><p class="isSelectedEnd"><span>Sistema exibiu a mensagem:</span></p><p class="isSelectedEnd"><span>"Campo obrigatório."</span></p><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Aprovado</span></p><div contenteditable="false"><hr></div><h3><span>CT02 – E-mail Inválido</span></h3><p class="isSelectedEnd"><strong><span>Dados utilizados:</span></strong></p><ul data-spread="false"><li><span>E-mail: usuarioemail.com</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado obtido:</span></strong></p><p class="isSelectedEnd"><span>Sistema exibiu a mensagem:</span></p><p class="isSelectedEnd"><span>"E-mail inválido."</span></p><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Aprovado</span></p><div contenteditable="false"><hr></div><h3><span>CT03 – Usuário Não Encontrado</span></h3><p class="isSelectedEnd"><strong><span>Dados utilizados:</span></strong></p><ul data-spread="false"><li><span>E-mail: </span><a href="mailto:naocadastrado@fastrh.com"><span>naocadastrado@fastrh.com</span></a></li></ul><p class="isSelectedEnd"><strong><span>Resultado obtido:</span></strong></p><p class="isSelectedEnd"><span>Sistema exibiu a mensagem:</span></p><p class="isSelectedEnd"><span>"Usuário não encontrado."</span></p><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Aprovado</span></p><div contenteditable="false"><hr></div><h3><span>CT04 – E-mail Válido</span></h3><p class="isSelectedEnd"><strong><span>Dados utilizados:</span></strong></p><ul data-spread="false"><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li></ul><p class="isSelectedEnd"><strong><span>Resultado obtido:</span></strong></p><p class="isSelectedEnd"><span>Sistema exibiu a mensagem:</span></p><p class="isSelectedEnd"><span>"Link enviado com sucesso."</span></p><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Aprovado</span></p><h2><span>Conclusão</span></h2><p><span>Os testes executados validaram os principais cenários da funcionalidade de recuperação de senha. Todos os comportamentos observados corresponderam aos resultados esperados definidos na modelagem do teste, não sendo identificadas falhas durante a execução.</span></p><!--EndFragment-->
</body>
</html>Informações Gerais

Funcionalidade Testada: Recuperação de Senha

Técnica Aplicada: Particionamento de Equivalência

Ferramenta de Automação: Cypress

Data da Execução: 04/06/2026

<h3>Resumo da Execução</h3>

<table border="1">
    <thead>
        <tr>
            <th>Caso de Teste</th>
            <th>Descrição</th>
            <th>Resultado Esperado</th>
            <th>Resultado Obtido</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>CT01</td>
            <td>Campo e-mail vazio</td>
            <td>Exibir mensagem de campo obrigatório</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT02</td>
            <td>E-mail inválido</td>
            <td>Exibir mensagem de e-mail inválido</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT03</td>
            <td>Usuário inexistente</td>
            <td>Exibir mensagem de usuário não encontrado</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT04</td>
            <td>E-mail válido</td>
            <td>Enviar link de recuperação</td>
            <td>Link enviado com sucesso</td>
            <td>Aprovado</td>
        </tr>
    </tbody>
</table>
Evidências dos Testes
CT01 – Campo E-mail Vazio

Dados utilizados:

E-mail: vazio

Resultado obtido:

Sistema exibiu a mensagem:

"Campo obrigatório."

Status: Aprovado

CT02 – E-mail Inválido

Dados utilizados:

E-mail: usuarioemail.com

Resultado obtido:

Sistema exibiu a mensagem:

"E-mail inválido."

Status: Aprovado

CT03 – Usuário Não Encontrado

Dados utilizados:

E-mail: [naocadastrado@fastrh.com](mailto:naocadastrado@fastrh.com)

Resultado obtido:

Sistema exibiu a mensagem:

"Usuário não encontrado."

Status: Aprovado

CT04 – E-mail Válido

Dados utilizados:

E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)

Resultado obtido:

Sistema exibiu a mensagem:

"Link enviado com sucesso."

Status: Aprovado

Conclusão

Os testes executados validaram os principais cenários da funcionalidade de recuperação de senha. Todos os comportamentos observados corresponderam aos resultados esperados definidos na modelagem do teste, não sendo identificadas falhas durante a execução.
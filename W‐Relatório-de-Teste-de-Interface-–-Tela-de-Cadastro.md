<html>
<body>
<!--StartFragment--><h2><span>Informações Gerais</span></h2><p class="isSelectedEnd"><strong><span>Funcionalidade Testada:</span></strong><span> Cadastro de Usuário</span></p><p class="isSelectedEnd"><strong><span>Técnica Aplicada:</span></strong><span> Análise de Valor Limite</span></p><p class="isSelectedEnd"><strong><span>Ferramenta de Automação:</span></strong><span> Cypress</span></p><p class="isSelectedEnd"><strong><span>Data da Execução:</span></strong><span> 04/06/2026</span></p><h2><span>Resumo da Execução</span></h2>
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
            <td>Nome com 1 caractere</td>
            <td>Exibir mensagem de erro</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT02</td>
            <td>Nome com 2 caracteres</td>
            <td>Permitir cadastro</td>
            <td>Cadastro permitido</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT03</td>
            <td>Senha com 7 caracteres</td>
            <td>Exibir mensagem de erro</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT04</td>
            <td>Senha com 8 caracteres</td>
            <td>Realizar cadastro</td>
            <td>Cadastro realizado com sucesso</td>
            <td>Aprovado</td>
        </tr>
    </tbody>
</table>

<h2><span>Evidências dos Testes</span></h2><h3><span>CT01 – Nome abaixo do limite mínimo</span></h3><p class="isSelectedEnd"><strong><span>Dados utilizados:</span></strong></p><ul data-spread="false"><li><span>Nome: A</span></li><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li><li><span>Senha: 12345678</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado obtido:</span></strong></p><p class="isSelectedEnd"><span>Sistema exibiu mensagem informando que o nome deve possuir mais caracteres.</span></p><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Aprovado</span></p><div contenteditable="false"><hr></div><h3><span>CT02 – Nome no limite mínimo</span></h3><p class="isSelectedEnd"><strong><span>Dados utilizados:</span></strong></p><ul data-spread="false"><li><span>Nome: Ana</span></li><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li><li><span>Senha: 12345678</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado obtido:</span></strong></p><p class="isSelectedEnd"><span>Cadastro realizado normalmente.</span></p><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Aprovado</span></p><div contenteditable="false"><hr></div><h3><span>CT03 – Senha abaixo do limite mínimo</span></h3><p class="isSelectedEnd"><strong><span>Dados utilizados:</span></strong></p><ul data-spread="false"><li><span>Nome: Ana Silva</span></li><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li><li><span>Senha: 1234567</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado obtido:</span></strong></p><p class="isSelectedEnd"><span>Sistema exibiu mensagem "Senha deve possuir no mínimo 8 caracteres".</span></p><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Aprovado</span></p><div contenteditable="false"><hr></div><h3><span>CT04 – Senha no limite mínimo</span></h3><p class="isSelectedEnd"><strong><span>Dados utilizados:</span></strong></p><ul data-spread="false"><li><span>Nome: Ana Silva</span></li><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li><li><span>Senha: 12345678</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado obtido:</span></strong></p><p class="isSelectedEnd"><span>Cadastro realizado com sucesso.</span></p><p class="isSelectedEnd"><strong><span>Status:</span></strong><span> Aprovado</span></p><h2><span>Conclusão</span></h2><p><span>Os testes executados validaram os limites mínimos definidos para os campos Nome e Senha. Todos os cenários apresentaram comportamento compatível com os resultados esperados, não sendo identificadas falhas durante a execução dos testes.</span></p><!--EndFragment-->
</body>
</html>Informações Gerais

Funcionalidade Testada: Cadastro de Usuário

Técnica Aplicada: Análise de Valor Limite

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
            <td>Nome com 1 caractere</td>
            <td>Exibir mensagem de erro</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT02</td>
            <td>Nome com 2 caracteres</td>
            <td>Permitir cadastro</td>
            <td>Cadastro permitido</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT03</td>
            <td>Senha com 7 caracteres</td>
            <td>Exibir mensagem de erro</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT04</td>
            <td>Senha com 8 caracteres</td>
            <td>Realizar cadastro</td>
            <td>Cadastro realizado com sucesso</td>
            <td>Aprovado</td>
        </tr>
    </tbody>
</table>
Evidências dos Testes
CT01 – Nome abaixo do limite mínimo

Dados utilizados:

Nome: A
E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)
Senha: 12345678

Resultado obtido:

Sistema exibiu mensagem informando que o nome deve possuir mais caracteres.

Status: Aprovado

CT02 – Nome no limite mínimo

Dados utilizados:

Nome: Ana
E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)
Senha: 12345678

Resultado obtido:

Cadastro realizado normalmente.

Status: Aprovado

CT03 – Senha abaixo do limite mínimo

Dados utilizados:

Nome: Ana Silva
E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)
Senha: 1234567

Resultado obtido:

Sistema exibiu mensagem "Senha deve possuir no mínimo 8 caracteres".

Status: Aprovado

CT04 – Senha no limite mínimo

Dados utilizados:

Nome: Ana Silva
E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)
Senha: 12345678

Resultado obtido:

Cadastro realizado com sucesso.

Status: Aprovado

Conclusão

Os testes executados validaram os limites mínimos definidos para os campos Nome e Senha. Todos os cenários apresentaram comportamento compatível com os resultados esperados, não sendo identificadas falhas durante a execução dos testes.
<html>
<body>
<!--StartFragment--><h2><span>Informações Gerais</span></h2><p class="isSelectedEnd"><strong><span>Funcionalidade Testada:</span></strong><span> Tela de Login</span></p><p class="isSelectedEnd"><strong><span>Técnica Aplicada:</span></strong><span> Particionamento de Equivalência</span></p><p class="isSelectedEnd"><strong><span>Ambiente:</span></strong><span> Navegador Web (Google Chrome)</span></p><p class="isSelectedEnd"><strong><span>Data da Execução:</span></strong><span> 04/06/2026</span></p><h2><span>Casos de Teste Executados</span></h2>
<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Cenário</th>
            <th>Resultado Esperado</th>
            <th>Resultado Obtido</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>CT01</td>
            <td>Campos vazios</td>
            <td>Exibir mensagem de campos obrigatórios</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT02</td>
            <td>E-mail inválido</td>
            <td>Exibir erro de validação</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT03</td>
            <td>Senha incorreta</td>
            <td>Exibir mensagem de credenciais inválidas</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT04</td>
            <td>Login válido</td>
            <td>Redirecionar para página inicial</td>
            <td>Login realizado com sucesso</td>
            <td>Aprovado</td>
        </tr>
    </tbody>
</table>

<h2><span>Evidências</span></h2><h3><span>CT01 – Campos Vazios</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>E-mail: vazio</span></li><li><span>Senha: vazia</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado Obtido:</span></strong></p><p class="isSelectedEnd"><span>Sistema exibiu a mensagem:</span></p><p class="isSelectedEnd"><span>"Preencha os campos obrigatórios."</span></p><div contenteditable="false"><hr></div><h3><span>CT02 – E-mail Inválido</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>E-mail: usuario.com</span></li><li><span>Senha: 12345678</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado Obtido:</span></strong></p><p class="isSelectedEnd"><span>Sistema exibiu a mensagem:</span></p><p class="isSelectedEnd"><span>"E-mail inválido."</span></p><div contenteditable="false"><hr></div><h3><span>CT03 – Senha Incorreta</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li><li><span>Senha: senhaerrada</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado Obtido:</span></strong></p><p class="isSelectedEnd"><span>Sistema exibiu a mensagem:</span></p><p class="isSelectedEnd"><span>"Usuário ou senha inválidos."</span></p><div contenteditable="false"><hr></div><h3><span>CT04 – Login Válido</span></h3><p class="isSelectedEnd"><strong><span>Entrada:</span></strong></p><ul data-spread="false"><li><span>E-mail: </span><a href="mailto:usuario@fastrh.com"><span>usuario@fastrh.com</span></a></li><li><span>Senha: 12345678</span></li></ul><p class="isSelectedEnd"><strong><span>Resultado Obtido:</span></strong></p><p class="isSelectedEnd"><span>Usuário autenticado e redirecionado para a página principal do sistema.</span></p><h2><span>Conclusão</span></h2><p><span>Todos os casos de teste executados apresentaram comportamento compatível com os resultados esperados. Nenhuma falha funcional foi identificada durante a execução dos testes da interface de login.</span></p><!--EndFragment-->
</body>
</html>Informações Gerais

Funcionalidade Testada: Tela de Login

Técnica Aplicada: Particionamento de Equivalência

Ambiente: Navegador Web (Google Chrome)

Data da Execução: 04/06/2026

<h3>Casos de Teste Executados</h3>

<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Cenário</th>
            <th>Resultado Esperado</th>
            <th>Resultado Obtido</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>CT01</td>
            <td>Campos vazios</td>
            <td>Exibir mensagem de campos obrigatórios</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT02</td>
            <td>E-mail inválido</td>
            <td>Exibir erro de validação</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT03</td>
            <td>Senha incorreta</td>
            <td>Exibir mensagem de credenciais inválidas</td>
            <td>Mensagem exibida corretamente</td>
            <td>Aprovado</td>
        </tr>
        <tr>
            <td>CT04</td>
            <td>Login válido</td>
            <td>Redirecionar para página inicial</td>
            <td>Login realizado com sucesso</td>
            <td>Aprovado</td>
        </tr>
    </tbody>
</table>
Evidências
CT01 – Campos Vazios

Entrada:

E-mail: vazio
Senha: vazia

Resultado Obtido:

Sistema exibiu a mensagem:

"Preencha os campos obrigatórios."

CT02 – E-mail Inválido

Entrada:

E-mail: usuario.com
Senha: 12345678

Resultado Obtido:

Sistema exibiu a mensagem:

"E-mail inválido."

CT03 – Senha Incorreta

Entrada:

E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)
Senha: senhaerrada

Resultado Obtido:

Sistema exibiu a mensagem:

"Usuário ou senha inválidos."

CT04 – Login Válido

Entrada:

E-mail: [usuario@fastrh.com](mailto:usuario@fastrh.com)
Senha: 12345678

Resultado Obtido:

Usuário autenticado e redirecionado para a página principal do sistema.

Conclusão

Todos os casos de teste executados apresentaram comportamento compatível com os resultados esperados. Nenhuma falha funcional foi identificada durante a execução dos testes da interface de login.
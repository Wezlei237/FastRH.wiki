<h2>Requisitos</h2>

<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Requisito</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>R1</td>
            <td>RF1 – Importação de planilhas de jornada e vendas</td>
        </tr>
        <tr>
            <td>R2</td>
            <td>RF2 – Controle de domingos trabalhados</td>
        </tr>
        <tr>
            <td>R3</td>
            <td>RF3 – Registro de faltas</td>
        </tr>
        <tr>
            <td>R4</td>
            <td>RF4 – Registro de adiantamento salarial</td>
        </tr>
        <tr>
            <td>R5</td>
            <td>RF5 – Registro de comissões</td>
        </tr>
    </tbody>
</table>
<h2>Modos de Falha</h2>

<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Modo de Falha</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>F1</td>
            <td>Sistema aceita planilha com estrutura incorreta</td>
        </tr>
        <tr>
            <td>F2</td>
            <td>Dados importados para funcionário errado</td>
        </tr>
        <tr>
            <td>F3</td>
            <td>Horas extras calculadas incorretamente</td>
        </tr>
        <tr>
            <td>F4</td>
            <td>Domingo trabalhado não gera folga compensatória</td>
        </tr>
        <tr>
            <td>F5</td>
            <td>Saldo de folgas exibido incorretamente</td>
        </tr>
        <tr>
            <td>F6</td>
            <td>Falta registrada para funcionário incorreto</td>
        </tr>
        <tr>
            <td>F7</td>
            <td>Sistema permite adiantamento acima de 10% do salário</td>
        </tr>
        <tr>
            <td>F8</td>
            <td>Comissão calculada incorretamente</td>
        </tr>
        <tr>
            <td>F9</td>
            <td>Operações não ficam registradas no histórico</td>
        </tr>
        <tr>
            <td>F10</td>
            <td>Informações exibidas desatualizadas</td>
        </tr>
    </tbody>
</table>
<h2>Testes de Aceite</h2>

<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>T1</td>
            <td>Importação de planilha válida de jornada</td>
        </tr>
        <tr>
            <td>T2</td>
            <td>Importação de planilha válida de vendas</td>
        </tr>
        <tr>
            <td>T3</td>
            <td>Registro automático de folga após trabalho em domingo</td>
        </tr>
        <tr>
            <td>T4</td>
            <td>Registro de falta justificada</td>
        </tr>
        <tr>
            <td>T5</td>
            <td>Registro de falta injustificada</td>
        </tr>
        <tr>
            <td>T6</td>
            <td>Registro de adiantamento salarial</td>
        </tr>
        <tr>
            <td>T7</td>
            <td>Cálculo de comissão após importação</td>
        </tr>
    </tbody>
</table>
<h2>Testes de Controle de Falha</h2>

<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>TF1</td>
            <td>Importar planilha com colunas inválidas</td>
        </tr>
        <tr>
            <td>TF2</td>
            <td>Verificar associação correta de funcionários</td>
        </tr>
        <tr>
            <td>TF3</td>
            <td>Validar cálculo de horas extras</td>
        </tr>
        <tr>
            <td>TF4</td>
            <td>Validar identificação de domingos</td>
        </tr>
        <tr>
            <td>TF5</td>
            <td>Validar atualização do saldo de folgas</td>
        </tr>
        <tr>
            <td>TF6</td>
            <td>Validar funcionário selecionado para faltas</td>
        </tr>
        <tr>
            <td>TF7</td>
            <td>Validar limite de 10% para adiantamento</td>
        </tr>
        <tr>
            <td>TF8</td>
            <td>Validar cálculo de comissão</td>
        </tr>
        <tr>
            <td>TF9</td>
            <td>Validar registro no histórico</td>
        </tr>
        <tr>
            <td>TF10</td>
            <td>Validar atualização das informações exibidas</td>
        </tr>
    </tbody>
</table>
<h2>Matriz de Rastreabilidade</h2>

<table border="1">
    <thead>
        <tr>
            <th>Teste</th>
            <th>R1</th>
            <th>R2</th>
            <th>R3</th>
            <th>R4</th>
            <th>R5</th>
            <th>F1</th>
            <th>F2</th>
            <th>F3</th>
            <th>F4</th>
            <th>F5</th>
            <th>F6</th>
            <th>F7</th>
            <th>F8</th>
            <th>F9</th>
            <th>F10</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>T1</td>
            <td>A</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>C</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>T2</td>
            <td>I</td><td>-</td><td>-</td><td>-</td><td>I</td>
            <td>-</td><td>C</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>T3</td>
            <td>-</td><td>A</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>A</td><td>I</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>T4</td>
            <td>-</td><td>-</td><td>A</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>A</td><td>-</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>T5</td>
            <td>-</td><td>-</td><td>I</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>I</td><td>-</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>T6</td>
            <td>-</td><td>-</td><td>-</td><td>C</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>C</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>T7</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>C</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>C</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>TF1</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>A</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>TF2</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>I</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>TF3</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>R</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>TF4</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>A</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>TF5</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>C</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>TF6</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>A</td><td>-</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>TF7</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>R</td><td>-</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>TF8</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>I</td><td>-</td><td>-</td>
        </tr>

        <tr>
            <td>TF9</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>C</td><td>-</td>
        </tr>

        <tr>
            <td>TF10</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>-</td>
            <td>-</td><td>-</td><td>-</td><td>-</td><td>P</td>
        </tr>
    </tbody>
</table>
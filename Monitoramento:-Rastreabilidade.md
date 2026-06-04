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
        <tr><td>T1</td><td>Importação de planilha de jornada válida (.xls)</td></tr>
        <tr><td>T2</td><td>Importação de planilha de jornada válida (.xlsx)</td></tr>
        <tr><td>T3</td><td>Importação de planilha de vendas válida</td></tr>
        <tr><td>T4</td><td>Cálculo correto de horas trabalhadas</td></tr>
        <tr><td>T5</td><td>Cálculo correto de horas extras</td></tr>
        <tr><td>T6</td><td>Cálculo correto de horas faltantes</td></tr>
        <tr><td>T7</td><td>Identificação automática de domingo trabalhado</td></tr>
        <tr><td>T8</td><td>Geração automática de folga compensatória</td></tr>
        <tr><td>T9</td><td>Consulta do saldo de folgas</td></tr>
        <tr><td>T10</td><td>Registro de falta justificada</td></tr>
        <tr><td>T11</td><td>Registro de falta injustificada</td></tr>
        <tr><td>T12</td><td>Registro de adiantamento salarial dentro do limite</td></tr>
        <tr><td>T13</td><td>Registro manual de comissão</td></tr>
        <tr><td>T14</td><td>Importação de comissão via planilha</td></tr>
        <tr><td>T15</td><td>Consulta do histórico de operações</td></tr>
    </tbody>
</table>
<h2>Testes de Controle de Falha</h2>

<table border="1">
    <thead>
        <tr>
            <th>ID</th>
            <th>Descrição</th>
            <th>Modo de Falha Relacionado</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>TF1</td>
            <td>Importar planilha sem coluna "Nome do Funcionário"</td>
            <td>F1</td>
        </tr>
        <tr>
            <td>TF2</td>
            <td>Importar planilha sem coluna "Data"</td>
            <td>F15</td>
        </tr>
        <tr>
            <td>TF3</td>
            <td>Importar planilha com formato inválido (.pdf)</td>
            <td>F11</td>
        </tr>
        <tr>
            <td>TF4</td>
            <td>Verificar associação incorreta de funcionário</td>
            <td>F2</td>
        </tr>
        <tr>
            <td>TF5</td>
            <td>Validar cálculo incorreto de horas extras</td>
            <td>F3</td>
        </tr>
        <tr>
            <td>TF6</td>
            <td>Validar cálculo incorreto de horas faltantes</td>
            <td>F12</td>
        </tr>
        <tr>
            <td>TF7</td>
            <td>Validar falha na identificação de domingo</td>
            <td>F13</td>
        </tr>
        <tr>
            <td>TF8</td>
            <td>Validar falha na geração de folga compensatória</td>
            <td>F4</td>
        </tr>
        <tr>
            <td>TF9</td>
            <td>Validar erro na atualização do saldo de folgas</td>
            <td>F5</td>
        </tr>
        <tr>
            <td>TF10</td>
            <td>Registrar falta para funcionário incorreto</td>
            <td>F6</td>
        </tr>
        <tr>
            <td>TF11</td>
            <td>Registrar adiantamento acima de 10% do salário</td>
            <td>F7</td>
        </tr>
        <tr>
            <td>TF12</td>
            <td>Validar cálculo incorreto de comissão</td>
            <td>F8</td>
        </tr>
        <tr>
            <td>TF13</td>
            <td>Validar perda de registros do histórico</td>
            <td>F9</td>
        </tr>
        <tr>
            <td>TF14</td>
            <td>Validar exibição de informações desatualizadas</td>
            <td>F10</td>
        </tr>
        <tr>
            <td>TF15</td>
            <td>Validar duplicação de registros após importação</td>
            <td>F14</td>
        </tr>
    </tbody>
</table>
<div style="overflow-x:auto;">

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
            <th>F11</th>
            <th>F12</th>
            <th>F13</th>
            <th>F14</th>
            <th>F15</th>
        </tr>
    </thead>
    <tbody>

       <tbody>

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
<th>F11</th>
<th>F12</th>
<th>F13</th>
<th>F14</th>
<th>F15</th>
</tr>

<tr><td>T1</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T2</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T3</td><td>I</td><td>-</td><td>-</td><td>-</td><td>I</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T4</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T5</td><td>C</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>C</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T6</td><td>C</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>C</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T7</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td></tr>

<tr><td>T8</td><td>-</td><td>I</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>I</td><td>I</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T9</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T10</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T11</td><td>-</td><td>-</td><td>I</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>I</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T12</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T13</td><td>-</td><td>-</td><td>-</td><td>-</td><td>C</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>C</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T14</td><td>-</td><td>-</td><td>-</td><td>-</td><td>I</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>I</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>T15</td><td>I</td><td>I</td><td>I</td><td>I</td><td>I</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>I</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF1</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF2</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF3</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>R</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF4</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>I</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF5</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF6</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF7</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>C</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF8</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>I</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF9</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>C</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF10</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>P</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF11</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF12</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>R</td><td>-</td><td>-</td><td>-</td></tr>

<tr><td>TF13</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>C</td><td>-</td><td>-</td></tr>

<tr><td>TF14</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td><td>-</td></tr>

<tr><td>TF15</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>A</td></tr>

    </tbody>
</table>
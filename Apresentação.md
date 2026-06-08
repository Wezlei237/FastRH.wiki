# Objetivo Geral
O FastRH é um sistema web desenvolvido para auxiliar o setor de Recursos Humanos na gestão e processamento de informações relacionadas à jornada de trabalho dos funcionários, O sistema permite importar planilhas no formato .xls ou .xlsx contendo registros de jornada e outras informações administrativas, automatizando cálculos e controles que normalmente são feitos manualmente em planilhas. O objetivo principal do sistema é reduzir erros operacionais, aumentar a produtividade do RH e facilitar o controle de informações trabalhistas. O sistema centraliza essas informações em um só lugar e gera resultados de forma automatizada, permitindo maior confiabilidade no processamento de dados.

# Requisito Funcional
O sistema deve permitir a importação de arquivos .xls ou .xlsx contendo registros de jornada de trabalho para processamento automático.

Referências: HdU1 HdU4 RdN1 RdN2 RdN3 RdN8

Dado que o usuário está na página de importação Quando ele selecionar um arquivo .xls válido E confirmar o envio Então o sistema deve importar os dados da planilha E exibir uma mensagem de sucesso

# Tabela FMEA
<table>
  <tr>
    <th>Função</th>
    <th>Modo de Falha</th>
    <th>Efeito da Falha</th>
    <th>Causa</th>
    <th>Severidade(S)</th>
    <th>Ocorrência(O)</th>
    <th>Detecção(D)</th>
    <th>RPN</th>
  </tr>
  <tr>
    <th>Importar planilhas de jornada</th>
    <th>Sistema aceita planilha com estrutura incorreta</th>
    <th>Cálculos de horas incorretos ou falha no processamento</th>
    <th>Validação insuficiente das colunas obrigatórias</th>
    <th>8</th>
    <th>5</th>
    <th>4</th>
    <th>160</th>
  </tr>
  <tr>
    <th>Importar planilhas de jornada</th>
    <th>Dados de funcionários são importados para o funcionário errado</th>
    <th>Informações trabalhistas incorretas</th>
    <th>Erro na associação do nome do funcionário</th>
    <th>9</th>
    <th>3</th>
    <th>5</th>
    <th>135</th>
  </tr>
  <tr>
    <th>Cálculo de Horas</th>
    <th>Horas extras calculadas incorretamente</th>
    <th>Pagamento incorreto ao funcionário</th>
    <th>Erro na lógica de cálculo</th>
    <th>10</th>
    <th>4</th>
    <th>4</th>
    <th>160</th>
  </tr>
  <tr>
    <th>Controle de Domingos</th>
    <th>Domingo trabalhado não gera folga compensatória</th>
    <th>Descumprimento de regra trabalhista</th>
    <th>Falha na identificação da data como domingo</th>
    <th>9</th>
    <th>3</th>
    <th>5</th>
    <th>135</th>
  </tr>
  <tr>
    <th>Controle de Folgas</th>
    <th>Saldo de folgas exibido incorretamente</th>
    <th>Controle inadequado de compensações</th>
    <th>Erro na atualização do saldo</th>
    <th>8</th>
    <th>4</th>
    <th>5</th>
    <th>160</th>
  </tr>
  <tr>
    <th>Registro de Faltas</th>
    <th>Falta registrada para funcionário incorreto</th>
    <th>Desconto indevido ou problemas administrativos</th>
    <th>Seleção incorreta ou falha de gravação</th>
    <th>8</th>
    <th>3</th>
    <th>5</th>
    <th>120</th>
  </tr>
  <tr>
    <th>Adiantamento Salarial</th>
    <th>Sistema permite valor acima de 10% do salário</th>
    <th>Descumprimento da regra de negócio</th>
    <th>Ausência de validação do limite</th>
    <th>9</th>
    <th>4</th>
    <th>3</th>
    <th>108</th>
  </tr>
  <tr>
    <th>Registro de Comissões</th>
    <th>Comissão calculada incorretamente</th>
    <th>Pagamento incorreto</th>
    <th>Erro na fórmula de cálculo</th>
    <th>9</th>
    <th>4</th>
    <th>4</th>
    <th>144</th>
  </tr>
  <tr>
    <th>Registro histórico</th>
    <th>Operações não ficam registradas</th>
    <th>Perda de rastreabilidade e auditoria</th>
    <th>Falha no mecanismo de log</th>
    <th>8</th>
    <th>3</th>
    <th>6</th>
    <th>144</th>
  </tr>
  <tr>
    <th>Consulta de dados</th>
    <th>Informações exibidas desatualizadas</th>
    <th>Decisões baseadas em dados incorretos</th>
    <th>Falha de sincronização ou atualização</th>
    <th>7</th>
    <th>4</th>
    <th>5</th>
    <th>140</th>
  </tr>
</table>

# Matriz Severidade x Ocorrência
<table>
  <tr>
    <th>Severidade x Ocorrência </th>
    <th>1</th>
    <th>2</th>
    <th>3</th>
    <th>4</th>
    <th>5</th>
    <th>6</th>
    <th>7</th>
    <th>8</th>
    <th>9</th>
    <th>10</th>
  </tr>
<tr>
    <th>1</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
  </tr>
  <tr>
    <th>2</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
  </tr>
  <tr>
    <th>3</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
  </tr>
  <tr>
    <th>4</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
  </tr>
  <tr>
    <th>5</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
  </tr>
  <tr>
    <th>6</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
  </tr>
  <tr>
    <th>7</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>F10</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
  </tr>
  <tr>
    <th>8</th>
    <th>-</th>
    <th>-</th>
    <th>F6,F9</th>
    <th>F5</th>
    <th>F1</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
  </tr>
  <tr>
    <th>9</th>
    <th>-</th>
    <th>-</th>
    <th>F2,F4</th>
    <th>F7,F8</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
  </tr>
  <tr>
    <th>10</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>F3</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
    <th>-</th>
  </tr>
</table>

# Controle de Risco

Descrição do teste: Importar planilhas válidas e inválidas verificando a presença das colunas obrigatórias.

Modo de falha controlado: Sistema aceita planilha com estrutura incorreta.

# Teste de API - Implementação de Planilha

    `Open Browser    http://localhost:8080/importacao.html    chrome`
    `Sleep    1s`

    `Choose File    id=arquivoImportacao    planilha_estrutura_invalida.xlsx`
    `Click Element   id=btnImportar`

    `Sleep    1s`

    `Element Text Should Be    id=mensagemErro    Erro estrutura invalida`

    `Capture Page Screenshot    evidencia_ct04_estrutura_invalida.png`
    `Close Browser`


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

<h1>Matriz de Risco (Severidade × Ocorrência)<h1>

## Alto Risco (RPN ≥ 150)
* Sistema aceita planilha com estrutura incorreta (160)
* Horas extras calculadas incorretamente (160)
* Saldo de folgas exibido incorretamente (160)
## Médio Risco (100 ≤ RPN < 150)
* Funcionário associado incorretamente (135)
* Domingo trabalhado sem folga compensatória (135)
* Comissão calculada incorretamente (144)
* Operações não registradas no histórico (144)
* Informações desatualizadas (140)
* Falta registrada para funcionário incorreto (120)
* Adiantamento acima do limite permitido (108)
* Alto Risco (RPN ≥ 150)
* Sistema aceita planilha com estrutura incorreta (160)
* Horas extras calculadas incorretamente (160)
* Saldo de folgas exibido incorretamente (160)
* Médio Risco (100 ≤ RPN < 150)
* Funcionário associado incorretamente (135)
* Domingo trabalhado sem folga compensatória (135)
* Comissão calculada incorretamente (144)
* Operações não registradas no histórico (144)
* Informações desatualizadas (140)
* Falta registrada para funcionário incorreto (120)
* Adiantamento acima do limite permitido (108)
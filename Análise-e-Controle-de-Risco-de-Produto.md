<html>
<body>
<!--StartFragment--><h2 data-section-id="1n5rcnp" data-start="158" data-end="172">Tabela FMEA</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Função | Modo de Falha | Efeito da Falha | Causa | Severidade (S) | Ocorrência (O) | Detecção (D) | RPN
-- | -- | -- | -- | -- | -- | -- | --
Importar planilhas de jornada | Sistema aceita planilha com estrutura incorreta | Cálculos de horas incorretos ou falha no processamento | Validação insuficiente das colunas obrigatórias | 8 | 5 | 4 | 160
Importar planilhas de jornada | Dados de funcionários são importados para o funcionário errado | Informações trabalhistas incorretas | Erro na associação do nome do funcionário | 9 | 3 | 5 | 135
Cálculo de horas | Horas extras calculadas incorretamente | Pagamento incorreto ao funcionário | Erro na lógica de cálculo | 10 | 4 | 4 | 160
Controle de domingos | Domingo trabalhado não gera folga compensatória | Descumprimento de regra trabalhista | Falha na identificação da data como domingo | 9 | 3 | 5 | 135
Controle de folgas | Saldo de folgas exibido incorretamente | Controle inadequado de compensações | Erro na atualização do saldo | 8 | 4 | 5 | 160
Registro de faltas | Falta registrada para funcionário incorreto | Desconto indevido ou problemas administrativos | Seleção incorreta ou falha de gravação | 8 | 3 | 5 | 120
Adiantamento salarial | Sistema permite valor acima de 10% do salário | Descumprimento da regra de negócio | Ausência de validação do limite | 9 | 4 | 3 | 108
Registro de comissões | Comissão calculada incorretamente | Pagamento incorreto | Erro na fórmula de cálculo | 9 | 4 | 4 | 144
Registro histórico | Operações não ficam registradas | Perda de rastreabilidade e auditoria | Falha no mecanismo de log | 8 | 3 | 6 | 144
Consulta de dados | Informações exibidas desatualizadas | Decisões baseadas em dados incorretos | Falha de sincronização ou atualização | 7 | 4 | 5 | 140

</div></div>
<hr data-start="2026" data-end="2029">
<h2 data-section-id="1nkjxa1" data-start="2031" data-end="2075">Matriz de Risco (Severidade × Ocorrência)</h2>
<h3 data-section-id="5cel8o" data-start="2077" data-end="2103">Alto Risco (RPN ≥ 150)</h3>
<ul data-start="2104" data-end="2253">
<li data-section-id="rim6v7" data-start="2104" data-end="2159">
Sistema aceita planilha com estrutura incorreta (160)
</li>
<li data-section-id="1bbz6xr" data-start="2160" data-end="2206">
Horas extras calculadas incorretamente (160)
</li>
<li data-section-id="18kt9gi" data-start="2207" data-end="2253">
Saldo de folgas exibido incorretamente (160)
</li>
</ul>
<h3 data-section-id="dyzcr8" data-start="2255" data-end="2288">Médio Risco (100 ≤ RPN &lt; 150)</h3>
<ul data-start="2289" data-end="2607">
<li data-section-id="k11wv3" data-start="2289" data-end="2333">
Funcionário associado incorretamente (135)
</li>
<li data-section-id="18c3dbk" data-start="2334" data-end="2384">
Domingo trabalhado sem folga compensatória (135)
</li>
<li data-section-id="cxb76o" data-start="2385" data-end="2426">
Comissão calculada incorretamente (144)
</li>
<li data-section-id="1srg43z" data-start="2427" data-end="2473">
Operações não registradas no histórico (144)
</li>
<li data-section-id="w6ypjn" data-start="2474" data-end="2508">
Informações desatualizadas (140)
</li>
<li data-section-id="1hzqhiw" data-start="2509" data-end="2560">
Falta registrada para funcionário incorreto (120)
</li>
<li data-section-id="10tidf6" data-start="2561" data-end="2607">
Adiantamento acima do limite permitido (108)</li></ul><!--EndFragment-->
</body>
</html>
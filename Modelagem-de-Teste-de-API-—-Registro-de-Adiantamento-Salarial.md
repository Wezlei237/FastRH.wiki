<html>
<body>
<!--StartFragment--><p class="isSelectedEnd">Endpoint</p><p class="isSelectedEnd">POST /adiantamento</p><p class="isSelectedEnd">Técnica Utilizada</p><p class="isSelectedEnd">Particionamento de Equivalência</p><p class="isSelectedEnd">Partições de Equivalência</p>
ÍndicePartiçãoResultado Esperado
--
P1 | Valor negativo ou zero | Retornar erro
P2 | Valor acima de 10% do salário | Retornar erro
P3 | Valor válido (até 10% do salário) | Adiantamento registrado

<p class="isSelectedEnd">Casos de Teste</p><p class="isSelectedEnd">CT01 — Valor negativo</p><p class="isSelectedEnd">{<br>"idFuncionario": 15,<br>"valor": -100.00<br>}</p><p class="isSelectedEnd">Resultado esperado: Valor de adiantamento inválido</p><p class="isSelectedEnd">CT02 — Valor acima do limite</p><p class="isSelectedEnd">{<br>"idFuncionario": 15,<br>"valor": 500.00<br>}</p><p class="isSelectedEnd">Considerando salário base de R$ 4.000,00.</p><p class="isSelectedEnd">Resultado esperado: Valor excede o limite de 10% do salário</p><p class="isSelectedEnd">CT03 — Valor válido</p><p class="isSelectedEnd">{<br>"idFuncionario": 15,<br>"valor": 300.00<br>}</p><p class="isSelectedEnd">Considerando salário base de R$ 4.000,00.</p><p>Resultado esperado: Adiantamento registrado com sucesso</p><!--EndFragment-->
</body>
</html>
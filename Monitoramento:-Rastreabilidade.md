# Requisitos
<html>
<body>
<!--StartFragment--><html><head></head><body>
ID | Requisito
-- | --
R1 | RF1 – Importação de planilhas de jornada e vendas
R2 | RF2 – Controle de domingos trabalhados
R3 | RF3 – Registro de faltas
R4 | RF4 – Registro de adiantamento salarial
R5 | RF5 – Registro de comissões

</body></html><!--EndFragment-->
</body>
</html>

# Modos de Falha
<html>
<body>
<!--StartFragment--><html><head></head><body>
ID | Modo de Falha
-- | --
F1 | Sistema aceita planilha com estrutura incorreta
F2 | Dados importados para funcionário errado
F3 | Horas extras calculadas incorretamente
F4 | Domingo trabalhado não gera folga compensatória
F5 | Saldo de folgas exibido incorretamente
F6 | Falta registrada para funcionário incorreto
F7 | Sistema permite adiantamento acima de 10% do salário
F8 | Comissão calculada incorretamente
F9 | Operações não ficam registradas no histórico
F10 | Informações exibidas desatualizadas

</body></html><!--EndFragment-->
</body>
</html>

# Testes de Aceite
<html>
<body>
<!--StartFragment--><html><head></head><body>
ID | Descrição
-- | --
T1 | Importação de planilha válida de jornada
T2 | Importação de planilha válida de vendas
T3 | Registro automático de folga após trabalho em domingo
T4 | Registro de falta justificada
T5 | Registro de falta injustificada
T6 | Registro de adiantamento salarial
T7 | Cálculo de comissão após importação

</body></html><!--EndFragment-->
</body>
</html>

# Testes de Controle de Falha
<html>
<body>
<!--StartFragment--><html><head></head><body>
ID | Descrição
-- | --
TF1 | Importar planilha com colunas inválidas
TF2 | Verificar associação correta de funcionários
TF3 | Validar cálculo de horas extras
TF4 | Validar identificação de domingos
TF5 | Validar atualização do saldo de folgas
TF6 | Validar funcionário selecionado para faltas
TF7 | Validar limite de 10% para adiantamento
TF8 | Validar cálculo de comissão
TF9 | Validar registro no histórico
TF10 | Validar atualização das informações exibidas

</body></html><!--EndFragment-->
</body>
</html>

# Matriz de Rastreabilidade
</html></html>
</body>
</body>
</html></html>
<html>
<html>
ID | RequisitoID | Requisito
-- | ---- | --
R1 | RF1 – Importação de planilhas de jornada e vendasR1 | RF1 – Importação de planilhas de jornada e vendas
R2 | RF2 – Controle de domingos trabalhadosR2 | RF2 – Controle de domingos trabalhados
R3 | RF3 – Registro de faltasR3 | RF3 – Registro de faltas
R4 | RF4 – Registro de adiantamento salarialR4 | RF4 – Registro de adiantamento salarial
R5 | RF5 – Registro de comissõesR5 | RF5 – Registro de comissões

</body></html><!--EndFragment-->
</body></html><!--EndFragment-->

Modos de Falha
<html>
<html>
ID | Modo de FalhaID | Modo de Falha
-- | ---- | --
F1 | Sistema aceita planilha com estrutura incorretaF1 | Sistema aceita planilha com estrutura incorreta
F2 | Dados importados para funcionário erradoF2 | Dados importados para funcionário errado
F3 | Horas extras calculadas incorretamenteF3 | Horas extras calculadas incorretamente
F4 | Domingo trabalhado não gera folga compensatóriaF4 | Domingo trabalhado não gera folga compensatória
F5 | Saldo de folgas exibido incorretamenteF5 | Saldo de folgas exibido incorretamente
F6 | Falta registrada para funcionário incorretoF6 | Falta registrada para funcionário incorreto
F7 | Sistema permite adiantamento acima de 10% do salárioF7 | Sistema permite adiantamento acima de 10% do salário
F8 | Comissão calculada incorretamenteF8 | Comissão calculada incorretamente
F9 | Operações não ficam registradas no históricoF9 | Operações não ficam registradas no histórico
F10 | Informações exibidas desatualizadasF10 | Informações exibidas desatualizadas

</body></html><!--EndFragment-->
</body></html><!--EndFragment-->
Testes


Testes de Controle de Falha
<html>
<html>
ID | DescriçãoID | Descrição
-- | ---- | --
TF1 | Importar planilha com colunas inválidasTF1 | Importar planilha com colunas inválidas
TF2 | Verificar associação correta de funcionáriosTF2 | Verificar associação correta de funcionários
TF3 | Validar cálculo de horas extrasTF3 | Validar cálculo de horas extras
TF4 | Validar identificação de domingosTF4 | Validar identificação de domingos
TF5 | Validar atualização do saldo de folgasTF5 | Validar atualização do saldo de folgas
TF6 | Validar funcionário selecionado para faltasTF6 | Validar funcionário selecionado para faltas
TF7 | Validar limite de 10% para adiantamentoTF7 | Validar limite de 10% para adiantamento
TF8 | Validar cálculo de comissãoTF8 | Validar cálculo de comissão
TF9 | Validar registro no históricoTF9 | Validar registro no histórico
TF10 | Validar atualização das informações exibidasTF10 | Validar atualização das informações exibidas

</body></html><!--EndFragment-->
</body></html><!--EndFragment-->


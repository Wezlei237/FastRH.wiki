## RF1: Importação de planilhas de jornada e vendas
Classificação: Funcional

O sistema deve permitir a importação de arquivos .xls ou .xlsx contendo registros de jornada de trabalho para processamento automático.

Referências: HdU1 HdU4 RdN1 RdN2 RdN3 RdN8

Dado que o usuário está na página de importação
Quando ele selecionar um arquivo .xls válido
E confirmar o envio
Então o sistema deve importar os dados da planilha
E exibir uma mensagem de sucesso

## RF2: Controle de domingos trabalhados

Classificação: Funcional

O sistema deve identificar automaticamente registros de trabalho realizados em domingos.

Referências:
RdN4 RdN5 HdU5


Dado que um registro de trabalho ocorre em um domingo
Quando o sistema processar a jornada
Então o sistema deve registrar um domingo trabalhado
E adicionar uma folga compensatória ao funcionário

## RF3: Registro de faltas

 Classificação: Funcional

O sistema deve permitir ao usuário registrar faltas de funcionários.

Referências:
HdU2 RdN6

## RF4: Registro de adiantamento salarial

Classificação: Funcional

O sistema deve permitir o registro de adiantamentos salariais.

Referências:
RdN7 HdU3


Dado que o usuário acessou o registro financeiro do funcionário
Quando inserir um valor de adiantamento
Então o sistema deve salvar o adiantamento no histórico financeiro


## RF5: Registro de comissões

Classificação: Funcional

O sistema deve permitir o registro e cálculo de comissões de funcionários.

Referências: 
HdU4 RdN8


Dado que o usuário possui dados de comissão
Quando registrar ou importar os dados
Então o sistema deve calcular o valor de comissão do funcionário




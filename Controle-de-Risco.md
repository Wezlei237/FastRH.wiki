# Controle de Risco (Ações Baseadas em Testes)
## CR1 – Validação da estrutura da planilha

Descrição do teste: Importar planilhas válidas e inválidas verificando a presença das colunas obrigatórias.

Modo de falha controlado: Sistema aceita planilha com estrutura incorreta.

## CR2 – Teste de cálculo de horas

Descrição do teste: Utilizar cenários conhecidos com horas normais, extras e faltantes e comparar os resultados calculados pelo sistema.

Modo de falha controlado: Horas extras calculadas incorretamente.

## CR3 – Teste de identificação de domingos

Descrição do teste: Importar registros contendo datas de domingo e verificar a geração automática da folga compensatória.

Modo de falha controlado: Domingo trabalhado não gera folga compensatória.

## CR4 – Teste de saldo de folgas

Descrição do teste: Registrar folgas acumuladas e utilizadas, verificando se o saldo é atualizado corretamente.

Modo de falha controlado: Saldo de folgas exibido incorretamente.

## CR5 – Teste de limite de adiantamento salarial

Descrição do teste: Tentar registrar adiantamentos abaixo, no limite e acima de 10% do salário.

Modo de falha controlado: Sistema permite valor acima de 10% do salário.

## CR6 – Teste de cálculo de comissão

Descrição do teste: Importar planilhas de vendas com valores conhecidos e validar os resultados das comissões.

Modo de falha controlado: Comissão calculada incorretamente.

## CR7 – Teste de auditoria

Descrição do teste: Executar operações de cadastro, alteração e exclusão verificando a gravação dos logs.

Modo de falha controlado: Operações não ficam registradas.

## CR8 – Teste de associação de funcionários

Descrição do teste: Importar registros de vários funcionários com nomes semelhantes e validar a associação correta dos dados.

Modo de falha controlado: Dados importados para funcionário errado.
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

## CR9 – Teste de duplicidade de funcionários
Descrição do teste: Tentar cadastrar funcionários com o mesmo CPF e matrícula verificando se o sistema impede registros duplicados.

Modo de falha controlado: Sistema permite cadastro duplicado de funcionários.

---

## CR10 – Teste de exportação de relatórios
Descrição do teste: Gerar relatórios em diferentes formatos (PDF e Excel) verificando integridade e consistência dos dados exportados.

Modo de falha controlado: Relatórios exportados com dados incorretos ou incompletos.

---

## CR11 – Teste de autenticação de usuários
Descrição do teste: Realizar tentativas de login com credenciais válidas e inválidas verificando o comportamento do sistema.

Modo de falha controlado: Usuários não autorizados conseguem acessar o sistema.

---

## CR12 – Teste de recuperação de senha
Descrição do teste: Solicitar recuperação de senha com e-mails válidos e inválidos verificando o envio correto das instruções.

Modo de falha controlado: Recuperação de senha não funciona corretamente.

---

 ## CR13 – Teste de desempenho na importação
Descrição do teste: Importar planilhas com grande volume de dados avaliando tempo de processamento e estabilidade do sistema.

Modo de falha controlado: Sistema apresenta lentidão ou falha ao importar grandes volumes de dados.

---

## CR14 – Teste de permissões de acesso
Descrição do teste: Validar diferentes perfis de usuário verificando acesso permitido e bloqueado para funcionalidades administrativas.

Modo de falha controlado: Usuário acessa funcionalidades sem permissão.

---

## CR15 – Teste de persistência de dados
Descrição do teste: Realizar cadastros e alterações verificando se os dados permanecem armazenados após reinicialização do sistema.

Modo de falha controlado: Dados cadastrados não são persistidos corretamente no banco de dados.

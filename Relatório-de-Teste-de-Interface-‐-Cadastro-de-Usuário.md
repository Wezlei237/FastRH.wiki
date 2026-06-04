Interface Testada

Tela de Cadastro de Usuário

Ferramentas Utilizadas

* Robot Framework
* SeleniumLibrary
* Google Chrome

Ambiente de Teste

URL: http://localhost:3000/cadastro

Data de Execução: DD/MM/AAAA

Casos de Teste Executados

CT01 - Cadastro com dados válidos

Resultado esperado:

Cadastro realizado com sucesso.

Resultado obtido:

Cadastro realizado com sucesso.

Status:

Aprovado

CT02 - Nome obrigatório

Resultado esperado:

Nome obrigatório.

Resultado obtido:

Nome obrigatório.

Status:

Aprovado

CT03 - Email inválido

Resultado esperado:

Email inválido.

Resultado obtido:

Email inválido.

Status:

Aprovado

CT04 - Senha obrigatória

Resultado esperado:

Senha obrigatória.

Resultado obtido:

Senha obrigatória.

Status:

Aprovado

CT05 - Senhas diferentes

Resultado esperado:

Senhas diferentes.

Resultado obtido:

Senhas diferentes.

Status:

Aprovado

Arquivos de Evidência

report.html

log.html

output.xml

Links para os Arquivos

* report.html: inserir link do arquivo no repositório
* log.html: inserir link do arquivo no repositório
* output.xml: inserir link do arquivo no repositório

Comando Executado

robot cadastro.robot

Resumo dos Resultados

Total de testes: 5

Aprovados: 5

Reprovados: 0

Conclusão

Os testes automatizados da tela de cadastro foram executados com Robot Framework e SeleniumLibrary. Todos os cenários definidos na modelagem apresentaram os resultados esperados, sem divergências entre os resultados obtidos e os resultados esperados.

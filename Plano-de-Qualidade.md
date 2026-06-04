<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plano de Qualidade – FastRH</h1>
<blockquote>
<p>Baseado no modelo de qualidade definido pela <strong>ISO/IEC 25010</strong></p>
</blockquote>
<hr>
<h2>1. Índice de Atributos de Qualidade</h2>
<h3>1.1 Atributos Selecionados e Justificativas</h3>
<hr>
<h4>✅ Funcionalidade (Functional Suitability)</h4>
<p><strong>Justificativa:</strong> O FastRH executa operações críticas de RH — importação de planilhas, cálculo de horas extras, controle de folgas e comissões. Qualquer falha funcional impacta diretamente a folha de pagamento dos funcionários. É o atributo mais prioritário do sistema.</p>

Subcaracterística | Meta / Critério Mensurável
-- | --
Completude funcional | 100% dos RF documentados (RF1–RF5) implementados e testáveis
Correção funcional | 0 erros em cálculos de horas extras, folgas e comissões nos testes
Adequação funcional | Importação aceita corretamente arquivos .xls e .xlsx conforme RdN1 e RdN2


<hr>
<h3>2.2 Ferramentas e Procedimentos de Medição</h3>
<h4>Funcionalidade e Confiabilidade</h4>
<p><strong>Procedimento (executável no projeto):</strong></p>
<ul>
<li>Executar os cenários BDD descritos nos RF (ex.: importar arquivo válido → verificar mensagem de sucesso; importar arquivo inválido → verificar tratamento de erro)</li>
<li>Registrar resultados em tabela: RF testado, resultado esperado, resultado obtido, passou/falhou</li>
</ul>
<p><strong>Ferramenta:</strong> Testes manuais documentados em planilha ou issues no GitHub; futuramente automatizáveis com JUnit (Java) ou Jest (JavaScript)</p>
<hr>
<h4>Usabilidade</h4>
<p><strong>Procedimento (executável no projeto):</strong></p>
<ul>
<li>Selecionar um participante não familiarizado com o sistema</li>
<li>Solicitar que realize as tarefas: (1) importar planilha, (2) registrar uma falta, (3) registrar adiantamento</li>
<li>Medir: número de cliques, tempo gasto, erros cometidos e dúvidas expressas</li>
</ul>
<p><strong>Ferramenta:</strong> Observação direta com anotação manual; formulário de feedback pós-tarefa (Google Forms)</p>
<hr>
<h4>Manutenibilidade</h4>
<p><strong>Procedimento (executável no projeto):</strong></p>
<ul>
<li>Mapear as funções de cálculo (horas extras, comissão, folgas) e verificar se cada uma possui ao menos um teste unitário</li>
<li>Calcular: (funções testadas / total de funções de cálculo) × 100</li>
</ul>
<p><strong>Ferramenta:</strong> Cobertura de código via IDE (ex.: IntelliJ IDEA com plugin de cobertura, ou relatório do Maven/Gradle)</p>
<hr>
<h4>Segurança</h4>
<p><strong>Procedimento (executável no projeto):</strong></p>
<ul>
<li>Tentar acessar páginas protegidas do sistema sem estar autenticado (ex.: acessar URL diretamente no navegador)</li>
<li>Verificar se o sistema redireciona para login ou retorna erro 401/403</li>
<li>Verificar se operações críticas (importação, registro de adiantamento) geram registro no histórico (RdN9)</li>
</ul>
<p><strong>Ferramenta:</strong> Testes manuais via navegador; verificação direta no banco de dados</p>
<hr>
<h3>2.3 Métodos Recomendados em Contexto Real (não viáveis no escopo do projeto)</h3>
<p>Os métodos abaixo são reconhecidos como boas práticas profissionais, mas não serão executados no âmbito desta disciplina devido a limitações de tempo, infraestrutura e recursos. A descrição abaixo indica como seriam aplicados em um ambiente real.</p>
<hr>
<h4>Testes de Carga e Estresse (para Confiabilidade)</h4>
<p><strong>Como seria aplicado:</strong> Em produção, ferramentas como <strong>Apache JMeter</strong> ou <strong>k6</strong> seriam utilizadas para simular centenas de usuários simultâneos importando planilhas e executando cálculos. O objetivo seria medir o comportamento do sistema sob alta demanda — tempo de resposta, taxa de erros e ponto de falha.</p>
<p><strong>Por que não é viável aqui:</strong> O sistema está em fase de desenvolvimento local, sem infraestrutura de servidor dedicada nem volume de dados real.</p>
<hr>
<h4>Auditoria de Segurança (Pentest)</h4>
<p><strong>Como seria aplicado:</strong> Um profissional de segurança executaria testes de penetração utilizando ferramentas como <strong>OWASP ZAP</strong> ou <strong>Burp Suite</strong> para identificar vulnerabilidades como SQL Injection, XSS e falhas de autenticação. Além disso, seria aplicado o checklist da <strong>OWASP Top 10</strong> para validar cada ponto de risco.</p>
<p><strong>Por que não é viável aqui:</strong> Requer conhecimento especializado em segurança ofensiva e ambiente configurado para testes controlados, além de dados sensíveis reais para simular ataques representativos.</p>
<hr>
<h4>Testes de Usabilidade Formais (UX Research)</h4>
<p><strong>Como seria aplicado:</strong> Seriam realizadas sessões estruturadas de teste com usuários reais do setor de RH, utilizando eye-tracking e gravação de tela. Os dados seriam analisados com métricas como <strong>SUS (System Usability Scale)</strong> para obter um índice quantitativo de usabilidade.</p>
<p><strong>Por que não é viável aqui:</strong> Requer recrutamento de participantes do público-alvo real (profissionais de RH), ferramentas específicas e tempo de análise que excedem o escopo da disciplina.</p>
<hr>
<h4>Análise Estática de Código (para Manutenibilidade)</h4>
<p><strong>Como seria aplicado:</strong> Ferramentas como <strong>SonarQube</strong> fariam análise contínua do código-fonte, identificando dívida técnica, duplicações, complexidade ciclomática elevada e violações de boas práticas. Os resultados alimentariam um painel de qualidade com nota geral do projeto.</p>
<p><strong>Por que não é viável aqui:</strong> A configuração do SonarQube requer servidor dedicado e integração com pipeline CI/CD, o que está fora do escopo atual do projeto.</p>
<hr>
<h2>Referências</h2>
<ul>
<li>ISO/IEC 25010:2011 – Systems and software Quality Requirements and Evaluation (SQuaRE)</li>
<li>Wiki do projeto FastRH: <a href="https://github.com/Wezlei237/FastRH/wiki/Requisitos-Funcionais">Requisitos Funcionais</a> | <a href="https://github.com/Wezlei237/FastRH/wiki/Regras-de-Neg%C3%B3cio">Regras de Negócio</a> | <a href="https://github.com/Wezlei237/FastRH/wiki/Objetivo-Geral">Objetivo Geral</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Plano de Qualidade – FastRH

> Baseado no modelo de qualidade definido pela **ISO/IEC 25010**

---

## 1. Índice de Atributos de Qualidade

### 1.1 Atributos Selecionados e Justificativas

---

#### ✅ Funcionalidade (Functional Suitability)

**Justificativa:** O FastRH executa operações críticas de RH — importação de planilhas, cálculo de horas extras, controle de folgas e comissões. Qualquer falha funcional impacta diretamente a folha de pagamento dos funcionários. É o atributo mais prioritário do sistema.

| Subcaracterística | Meta / Critério Mensurável |
|---|---|
| Completude funcional | 100% dos RF documentados (RF1–RF5) implementados e testáveis |
| Correção funcional | 0 erros em cálculos de horas extras, folgas e comissões nos testes |
| Adequação funcional | Importação aceita corretamente arquivos .xls e .xlsx conforme RdN1 e RdN2 |

---

#### ✅ Confiabilidade (Reliability)

**Justificativa:** O sistema processa dados sensíveis de jornada e pagamento. Falhas ou perda de dados podem gerar inconsistências trabalhistas e financeiras, tornando a confiabilidade um requisito essencial.

| Subcaracterística | Meta / Critério Mensurável |
|---|---|
| Maturidade | Taxa de falhas < 1% em execuções de importação e cálculo nos testes funcionais |
| Recuperabilidade | Em caso de falha na importação, o sistema deve exibir mensagem de erro sem corromper dados anteriores |
| Disponibilidade | Sistema acessível ≥ 95% do tempo em ambiente de testes locais |

---

#### ✅ Usabilidade (Usability)

**Justificativa:** O público-alvo são profissionais de RH, não necessariamente técnicos. A interface deve ser simples o suficiente para que o usuário consiga importar planilhas, registrar faltas e adiantamentos sem necessidade de treinamento extenso.

| Subcaracterística | Meta / Critério Mensurável |
|---|---|
| Reconhecibilidade | Usuário consegue localizar e executar a importação em até 3 cliques |
| Apreensibilidade | Novo usuário realiza a tarefa principal (importar planilha) sem auxílio após leitura de instrução de até 2 linhas |
| Operacionalidade | Mensagens de erro são exibidas em linguagem acessível (ex.: "Arquivo inválido. Use .xls ou .xlsx") |

---

#### ✅ Manutenibilidade (Maintainability)

**Justificativa:** Por ser um projeto acadêmico em desenvolvimento contínuo, o código precisa ser legível e modular para facilitar a adição de novas funcionalidades (ex.: novos tipos de cálculo) sem retrabalho excessivo.

| Subcaracterística | Meta / Critério Mensurável |
|---|---|
| Modularidade | Funções de importação, cálculo e registro estão em módulos separados |
| Modificabilidade | Adicionar um novo tipo de cálculo (ex.: hora noturna) requer alteração em no máximo 1 módulo |
| Testabilidade | ≥ 60% das funções de cálculo cobertas por testes unitários |

---

#### ✅ Segurança (Security)

**Justificativa:** O sistema manipula dados pessoais e financeiros de funcionários (salário, adiantamentos, jornada). Mesmo em contexto acadêmico, é necessário controle mínimo de acesso para proteger essas informações.

| Subcaracterística | Meta / Critério Mensurável |
|---|---|
| Confidencialidade | Acesso ao sistema restrito a usuários autenticados (login obrigatório) |
| Integridade | Dados importados não podem ser alterados manualmente sem registro no histórico (RdN9) |
| Responsabilização | Todas as operações ficam registradas com identificação do usuário responsável |

---

### 1.2 Resumo dos Índices Pretendidos

| Atributo | Peso / Prioridade | Meta Geral |
|---|---|---|
| Funcionalidade | Alta | RF1–RF5 implementados e corretos |
| Confiabilidade | Alta | < 1% de falha em operações críticas |
| Usabilidade | Média | Tarefa principal em ≤ 3 cliques |
| Manutenibilidade | Média | Cobertura de testes ≥ 60% nas funções de cálculo |
| Segurança | Média | Acesso autenticado e histórico de operações ativo |

---

## 2. Metodologia para Validação do Índice Obtido

### 2.1 Métricas Utilizadas

| Atributo | Métrica | Forma de Coleta |
|---|---|---|
| Funcionalidade | Taxa de casos de teste passando | Execução manual dos cenários BDD descritos nos RF |
| Confiabilidade | Taxa de falhas por importação | Registro de erros durante testes com arquivos válidos e inválidos |
| Usabilidade | Número de cliques para tarefa principal | Observação durante testes com usuário (colega simulando RH) |
| Manutenibilidade | Cobertura de testes unitários (%) | Ferramenta de cobertura integrada ao ambiente de desenvolvimento |
| Segurança | Tentativas de acesso sem autenticação bloqueadas | Testes manuais de acesso direto a rotas protegidas |

---

### 2.2 Ferramentas e Procedimentos de Medição

#### Funcionalidade e Confiabilidade

**Procedimento (executável no projeto):**
- Executar os cenários BDD descritos nos RF (ex.: importar arquivo válido → verificar mensagem de sucesso; importar arquivo inválido → verificar tratamento de erro)
- Registrar resultados em tabela: RF testado, resultado esperado, resultado obtido, passou/falhou

**Ferramenta:** Testes manuais documentados em planilha ou issues no GitHub; futuramente automatizáveis com JUnit (Java) ou Jest (JavaScript)

---

#### Usabilidade

**Procedimento (executável no projeto):**
- Selecionar um participante não familiarizado com o sistema
- Solicitar que realize as tarefas: (1) importar planilha, (2) registrar uma falta, (3) registrar adiantamento
- Medir: número de cliques, tempo gasto, erros cometidos e dúvidas expressas

**Ferramenta:** Observação direta com anotação manual; formulário de feedback pós-tarefa (Google Forms)

---

#### Manutenibilidade

**Procedimento (executável no projeto):**
- Mapear as funções de cálculo (horas extras, comissão, folgas) e verificar se cada uma possui ao menos um teste unitário
- Calcular: (funções testadas / total de funções de cálculo) × 100

**Ferramenta:** Cobertura de código via IDE (ex.: IntelliJ IDEA com plugin de cobertura, ou relatório do Maven/Gradle)

---

#### Segurança

**Procedimento (executável no projeto):**
- Tentar acessar páginas protegidas do sistema sem estar autenticado (ex.: acessar URL diretamente no navegador)
- Verificar se o sistema redireciona para login ou retorna erro 401/403
- Verificar se operações críticas (importação, registro de adiantamento) geram registro no histórico (RdN9)

**Ferramenta:** Testes manuais via navegador; verificação direta no banco de dados

---

### 2.3 Métodos Recomendados em Contexto Real (não viáveis no escopo do projeto)

Os métodos abaixo são reconhecidos como boas práticas profissionais, mas não serão executados no âmbito desta disciplina devido a limitações de tempo, infraestrutura e recursos. A descrição abaixo indica como seriam aplicados em um ambiente real.

---

#### Testes de Carga e Estresse (para Confiabilidade)

**Como seria aplicado:** Em produção, ferramentas como **Apache JMeter** ou **k6** seriam utilizadas para simular centenas de usuários simultâneos importando planilhas e executando cálculos. O objetivo seria medir o comportamento do sistema sob alta demanda — tempo de resposta, taxa de erros e ponto de falha.

**Por que não é viável aqui:** O sistema está em fase de desenvolvimento local, sem infraestrutura de servidor dedicada nem volume de dados real.

---

#### Auditoria de Segurança (Pentest)

**Como seria aplicado:** Um profissional de segurança executaria testes de penetração utilizando ferramentas como **OWASP ZAP** ou **Burp Suite** para identificar vulnerabilidades como SQL Injection, XSS e falhas de autenticação. Além disso, seria aplicado o checklist da **OWASP Top 10** para validar cada ponto de risco.

**Por que não é viável aqui:** Requer conhecimento especializado em segurança ofensiva e ambiente configurado para testes controlados, além de dados sensíveis reais para simular ataques representativos.

---

#### Testes de Usabilidade Formais (UX Research)

**Como seria aplicado:** Seriam realizadas sessões estruturadas de teste com usuários reais do setor de RH, utilizando eye-tracking e gravação de tela. Os dados seriam analisados com métricas como **SUS (System Usability Scale)** para obter um índice quantitativo de usabilidade.

**Por que não é viável aqui:** Requer recrutamento de participantes do público-alvo real (profissionais de RH), ferramentas específicas e tempo de análise que excedem o escopo da disciplina.

---

#### Análise Estática de Código (para Manutenibilidade)

**Como seria aplicado:** Ferramentas como **SonarQube** fariam análise contínua do código-fonte, identificando dívida técnica, duplicações, complexidade ciclomática elevada e violações de boas práticas. Os resultados alimentariam um painel de qualidade com nota geral do projeto.

**Por que não é viável aqui:** A configuração do SonarQube requer servidor dedicado e integração com pipeline CI/CD, o que está fora do escopo atual do projeto.

---

## Referências

- ISO/IEC 25010:2011 – Systems and software Quality Requirements and Evaluation (SQuaRE)
- Wiki do projeto FastRH: [[Requisitos Funcionais](https://github.com/Wezlei237/FastRH/wiki/Requisitos-Funcionais)](https://github.com/Wezlei237/FastRH/wiki/Requisitos-Funcionais) | [[Regras de Negócio](https://github.com/Wezlei237/FastRH/wiki/Regras-de-Neg%C3%B3cio)](https://github.com/Wezlei237/FastRH/wiki/Regras-de-Neg%C3%B3cio) | [[Objetivo Geral](https://github.com/Wezlei237/FastRH/wiki/Objetivo-Geral)](https://github.com/Wezlei237/FastRH/wiki/Objetivo-Geral)<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plano de Qualidade – FastRH</h1>
<blockquote>
<p>Baseado no modelo de qualidade definido pela <strong>ISO/IEC 25010</strong></p>
</blockquote>
<hr>
<h2>1. Índice de Atributos de Qualidade</h2>
<h3>1.1 Atributos Selecionados e Justificativas</h3>
<hr>
<h4>✅ Funcionalidade (Functional Suitability)</h4>
<p><strong>Justificativa:</strong> O FastRH executa operações críticas de RH — importação de planilhas, cálculo de horas extras, controle de folgas e comissões. Qualquer falha funcional impacta diretamente a folha de pagamento dos funcionários. É o atributo mais prioritário do sistema.</p>

Subcaracterística | Meta / Critério Mensurável
-- | --
Completude funcional | 100% dos RF documentados (RF1–RF5) implementados e testáveis
Correção funcional | 0 erros em cálculos de horas extras, folgas e comissões nos testes
Adequação funcional | Importação aceita corretamente arquivos .xls e .xlsx conforme RdN1 e RdN2


<hr>
<h3>2.2 Ferramentas e Procedimentos de Medição</h3>
<h4>Funcionalidade e Confiabilidade</h4>
<p><strong>Procedimento (executável no projeto):</strong></p>
<ul>
<li>Executar os cenários BDD descritos nos RF (ex.: importar arquivo válido → verificar mensagem de sucesso; importar arquivo inválido → verificar tratamento de erro)</li>
<li>Registrar resultados em tabela: RF testado, resultado esperado, resultado obtido, passou/falhou</li>
</ul>
<p><strong>Ferramenta:</strong> Testes manuais documentados em planilha ou issues no GitHub; futuramente automatizáveis com JUnit (Java) ou Jest (JavaScript)</p>
<hr>
<h4>Usabilidade</h4>
<p><strong>Procedimento (executável no projeto):</strong></p>
<ul>
<li>Selecionar um participante não familiarizado com o sistema</li>
<li>Solicitar que realize as tarefas: (1) importar planilha, (2) registrar uma falta, (3) registrar adiantamento</li>
<li>Medir: número de cliques, tempo gasto, erros cometidos e dúvidas expressas</li>
</ul>
<p><strong>Ferramenta:</strong> Observação direta com anotação manual; formulário de feedback pós-tarefa (Google Forms)</p>
<hr>
<h4>Manutenibilidade</h4>
<p><strong>Procedimento (executável no projeto):</strong></p>
<ul>
<li>Mapear as funções de cálculo (horas extras, comissão, folgas) e verificar se cada uma possui ao menos um teste unitário</li>
<li>Calcular: (funções testadas / total de funções de cálculo) × 100</li>
</ul>
<p><strong>Ferramenta:</strong> Cobertura de código via IDE (ex.: IntelliJ IDEA com plugin de cobertura, ou relatório do Maven/Gradle)</p>
<hr>
<h4>Segurança</h4>
<p><strong>Procedimento (executável no projeto):</strong></p>
<ul>
<li>Tentar acessar páginas protegidas do sistema sem estar autenticado (ex.: acessar URL diretamente no navegador)</li>
<li>Verificar se o sistema redireciona para login ou retorna erro 401/403</li>
<li>Verificar se operações críticas (importação, registro de adiantamento) geram registro no histórico (RdN9)</li>
</ul>
<p><strong>Ferramenta:</strong> Testes manuais via navegador; verificação direta no banco de dados</p>
<hr>
<h3>2.3 Métodos Recomendados em Contexto Real (não viáveis no escopo do projeto)</h3>
<p>Os métodos abaixo são reconhecidos como boas práticas profissionais, mas não serão executados no âmbito desta disciplina devido a limitações de tempo, infraestrutura e recursos. A descrição abaixo indica como seriam aplicados em um ambiente real.</p>
<hr>
<h4>Testes de Carga e Estresse (para Confiabilidade)</h4>
<p><strong>Como seria aplicado:</strong> Em produção, ferramentas como <strong>Apache JMeter</strong> ou <strong>k6</strong> seriam utilizadas para simular centenas de usuários simultâneos importando planilhas e executando cálculos. O objetivo seria medir o comportamento do sistema sob alta demanda — tempo de resposta, taxa de erros e ponto de falha.</p>
<p><strong>Por que não é viável aqui:</strong> O sistema está em fase de desenvolvimento local, sem infraestrutura de servidor dedicada nem volume de dados real.</p>
<hr>
<h4>Auditoria de Segurança (Pentest)</h4>
<p><strong>Como seria aplicado:</strong> Um profissional de segurança executaria testes de penetração utilizando ferramentas como <strong>OWASP ZAP</strong> ou <strong>Burp Suite</strong> para identificar vulnerabilidades como SQL Injection, XSS e falhas de autenticação. Além disso, seria aplicado o checklist da <strong>OWASP Top 10</strong> para validar cada ponto de risco.</p>
<p><strong>Por que não é viável aqui:</strong> Requer conhecimento especializado em segurança ofensiva e ambiente configurado para testes controlados, além de dados sensíveis reais para simular ataques representativos.</p>
<hr>
<h4>Testes de Usabilidade Formais (UX Research)</h4>
<p><strong>Como seria aplicado:</strong> Seriam realizadas sessões estruturadas de teste com usuários reais do setor de RH, utilizando eye-tracking e gravação de tela. Os dados seriam analisados com métricas como <strong>SUS (System Usability Scale)</strong> para obter um índice quantitativo de usabilidade.</p>
<p><strong>Por que não é viável aqui:</strong> Requer recrutamento de participantes do público-alvo real (profissionais de RH), ferramentas específicas e tempo de análise que excedem o escopo da disciplina.</p>
<hr>
<h4>Análise Estática de Código (para Manutenibilidade)</h4>
<p><strong>Como seria aplicado:</strong> Ferramentas como <strong>SonarQube</strong> fariam análise contínua do código-fonte, identificando dívida técnica, duplicações, complexidade ciclomática elevada e violações de boas práticas. Os resultados alimentariam um painel de qualidade com nota geral do projeto.</p>
<p><strong>Por que não é viável aqui:</strong> A configuração do SonarQube requer servidor dedicado e integração com pipeline CI/CD, o que está fora do escopo atual do projeto.</p>
<hr>
<h2>Referências</h2>
<ul>
<li>ISO/IEC 25010:2011 – Systems and software Quality Requirements and Evaluation (SQuaRE)</li>
<li>Wiki do projeto FastRH: <a href="https://github.com/Wezlei237/FastRH/wiki/Requisitos-Funcionais">Requisitos Funcionais</a> | <a href="https://github.com/Wezlei237/FastRH/wiki/Regras-de-Neg%C3%B3cio">Regras de Negócio</a> | <a href="https://github.com/Wezlei237/FastRH/wiki/Objetivo-Geral">Objetivo Geral</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Plano de Qualidade – FastRH

> Baseado no modelo de qualidade definido pela **ISO/IEC 25010**

---

## 1. Índice de Atributos de Qualidade

### 1.1 Atributos Selecionados e Justificativas

---

#### ✅ Funcionalidade (Functional Suitability)

**Justificativa:** O FastRH executa operações críticas de RH — importação de planilhas, cálculo de horas extras, controle de folgas e comissões. Qualquer falha funcional impacta diretamente a folha de pagamento dos funcionários. É o atributo mais prioritário do sistema.

| Subcaracterística | Meta / Critério Mensurável |
|---|---|
| Completude funcional | 100% dos RF documentados (RF1–RF5) implementados e testáveis |
| Correção funcional | 0 erros em cálculos de horas extras, folgas e comissões nos testes |
| Adequação funcional | Importação aceita corretamente arquivos .xls e .xlsx conforme RdN1 e RdN2 |

---

#### ✅ Confiabilidade (Reliability)

**Justificativa:** O sistema processa dados sensíveis de jornada e pagamento. Falhas ou perda de dados podem gerar inconsistências trabalhistas e financeiras, tornando a confiabilidade um requisito essencial.

| Subcaracterística | Meta / Critério Mensurável |
|---|---|
| Maturidade | Taxa de falhas < 1% em execuções de importação e cálculo nos testes funcionais |
| Recuperabilidade | Em caso de falha na importação, o sistema deve exibir mensagem de erro sem corromper dados anteriores |
| Disponibilidade | Sistema acessível ≥ 95% do tempo em ambiente de testes locais |

---

#### ✅ Usabilidade (Usability)

**Justificativa:** O público-alvo são profissionais de RH, não necessariamente técnicos. A interface deve ser simples o suficiente para que o usuário consiga importar planilhas, registrar faltas e adiantamentos sem necessidade de treinamento extenso.

| Subcaracterística | Meta / Critério Mensurável |
|---|---|
| Reconhecibilidade | Usuário consegue localizar e executar a importação em até 3 cliques |
| Apreensibilidade | Novo usuário realiza a tarefa principal (importar planilha) sem auxílio após leitura de instrução de até 2 linhas |
| Operacionalidade | Mensagens de erro são exibidas em linguagem acessível (ex.: "Arquivo inválido. Use .xls ou .xlsx") |

---

#### ✅ Manutenibilidade (Maintainability)

**Justificativa:** Por ser um projeto acadêmico em desenvolvimento contínuo, o código precisa ser legível e modular para facilitar a adição de novas funcionalidades (ex.: novos tipos de cálculo) sem retrabalho excessivo.

| Subcaracterística | Meta / Critério Mensurável |
|---|---|
| Modularidade | Funções de importação, cálculo e registro estão em módulos separados |
| Modificabilidade | Adicionar um novo tipo de cálculo (ex.: hora noturna) requer alteração em no máximo 1 módulo |
| Testabilidade | ≥ 60% das funções de cálculo cobertas por testes unitários |

---

#### ✅ Segurança (Security)

**Justificativa:** O sistema manipula dados pessoais e financeiros de funcionários (salário, adiantamentos, jornada). Mesmo em contexto acadêmico, é necessário controle mínimo de acesso para proteger essas informações.

| Subcaracterística | Meta / Critério Mensurável |
|---|---|
| Confidencialidade | Acesso ao sistema restrito a usuários autenticados (login obrigatório) |
| Integridade | Dados importados não podem ser alterados manualmente sem registro no histórico (RdN9) |
| Responsabilização | Todas as operações ficam registradas com identificação do usuário responsável |

---

### 1.2 Resumo dos Índices Pretendidos

| Atributo | Peso / Prioridade | Meta Geral |
|---|---|---|
| Funcionalidade | Alta | RF1–RF5 implementados e corretos |
| Confiabilidade | Alta | < 1% de falha em operações críticas |
| Usabilidade | Média | Tarefa principal em ≤ 3 cliques |
| Manutenibilidade | Média | Cobertura de testes ≥ 60% nas funções de cálculo |
| Segurança | Média | Acesso autenticado e histórico de operações ativo |

---

## 2. Metodologia para Validação do Índice Obtido

### 2.1 Métricas Utilizadas

| Atributo | Métrica | Forma de Coleta |
|---|---|---|
| Funcionalidade | Taxa de casos de teste passando | Execução manual dos cenários BDD descritos nos RF |
| Confiabilidade | Taxa de falhas por importação | Registro de erros durante testes com arquivos válidos e inválidos |
| Usabilidade | Número de cliques para tarefa principal | Observação durante testes com usuário (colega simulando RH) |
| Manutenibilidade | Cobertura de testes unitários (%) | Ferramenta de cobertura integrada ao ambiente de desenvolvimento |
| Segurança | Tentativas de acesso sem autenticação bloqueadas | Testes manuais de acesso direto a rotas protegidas |

---

### 2.2 Ferramentas e Procedimentos de Medição

#### Funcionalidade e Confiabilidade

**Procedimento (executável no projeto):**
- Executar os cenários BDD descritos nos RF (ex.: importar arquivo válido → verificar mensagem de sucesso; importar arquivo inválido → verificar tratamento de erro)
- Registrar resultados em tabela: RF testado, resultado esperado, resultado obtido, passou/falhou

**Ferramenta:** Testes manuais documentados em planilha ou issues no GitHub; futuramente automatizáveis com JUnit (Java) ou Jest (JavaScript)

---

#### Usabilidade

**Procedimento (executável no projeto):**
- Selecionar um participante não familiarizado com o sistema
- Solicitar que realize as tarefas: (1) importar planilha, (2) registrar uma falta, (3) registrar adiantamento
- Medir: número de cliques, tempo gasto, erros cometidos e dúvidas expressas

**Ferramenta:** Observação direta com anotação manual; formulário de feedback pós-tarefa (Google Forms)

---

#### Manutenibilidade

**Procedimento (executável no projeto):**
- Mapear as funções de cálculo (horas extras, comissão, folgas) e verificar se cada uma possui ao menos um teste unitário
- Calcular: (funções testadas / total de funções de cálculo) × 100

**Ferramenta:** Cobertura de código via IDE (ex.: IntelliJ IDEA com plugin de cobertura, ou relatório do Maven/Gradle)

---

#### Segurança

**Procedimento (executável no projeto):**
- Tentar acessar páginas protegidas do sistema sem estar autenticado (ex.: acessar URL diretamente no navegador)
- Verificar se o sistema redireciona para login ou retorna erro 401/403
- Verificar se operações críticas (importação, registro de adiantamento) geram registro no histórico (RdN9)

**Ferramenta:** Testes manuais via navegador; verificação direta no banco de dados

---

### 2.3 Métodos Recomendados em Contexto Real (não viáveis no escopo do projeto)

Os métodos abaixo são reconhecidos como boas práticas profissionais, mas não serão executados no âmbito desta disciplina devido a limitações de tempo, infraestrutura e recursos. A descrição abaixo indica como seriam aplicados em um ambiente real.

---

#### Testes de Carga e Estresse (para Confiabilidade)

**Como seria aplicado:** Em produção, ferramentas como **Apache JMeter** ou **k6** seriam utilizadas para simular centenas de usuários simultâneos importando planilhas e executando cálculos. O objetivo seria medir o comportamento do sistema sob alta demanda — tempo de resposta, taxa de erros e ponto de falha.

**Por que não é viável aqui:** O sistema está em fase de desenvolvimento local, sem infraestrutura de servidor dedicada nem volume de dados real.

---

#### Auditoria de Segurança (Pentest)

**Como seria aplicado:** Um profissional de segurança executaria testes de penetração utilizando ferramentas como **OWASP ZAP** ou **Burp Suite** para identificar vulnerabilidades como SQL Injection, XSS e falhas de autenticação. Além disso, seria aplicado o checklist da **OWASP Top 10** para validar cada ponto de risco.

**Por que não é viável aqui:** Requer conhecimento especializado em segurança ofensiva e ambiente configurado para testes controlados, além de dados sensíveis reais para simular ataques representativos.

---

#### Testes de Usabilidade Formais (UX Research)

**Como seria aplicado:** Seriam realizadas sessões estruturadas de teste com usuários reais do setor de RH, utilizando eye-tracking e gravação de tela. Os dados seriam analisados com métricas como **SUS (System Usability Scale)** para obter um índice quantitativo de usabilidade.

**Por que não é viável aqui:** Requer recrutamento de participantes do público-alvo real (profissionais de RH), ferramentas específicas e tempo de análise que excedem o escopo da disciplina.

---

#### Análise Estática de Código (para Manutenibilidade)

**Como seria aplicado:** Ferramentas como **SonarQube** fariam análise contínua do código-fonte, identificando dívida técnica, duplicações, complexidade ciclomática elevada e violações de boas práticas. Os resultados alimentariam um painel de qualidade com nota geral do projeto.

**Por que não é viável aqui:** A configuração do SonarQube requer servidor dedicado e integração com pipeline CI/CD, o que está fora do escopo atual do projeto.

---

## Referências

- ISO/IEC 25010:2011 – Systems and software Quality Requirements and Evaluation (SQuaRE)
- Wiki do projeto FastRH: [[Requisitos Funcionais](https://github.com/Wezlei237/FastRH/wiki/Requisitos-Funcionais)](https://github.com/Wezlei237/FastRH/wiki/Requisitos-Funcionais) | [[Regras de Negócio](https://github.com/Wezlei237/FastRH/wiki/Regras-de-Neg%C3%B3cio)](https://github.com/Wezlei237/FastRH/wiki/Regras-de-Neg%C3%B3cio) | [[Objetivo Geral](https://github.com/Wezlei237/FastRH/wiki/Objetivo-Geral)](https://github.com/Wezlei237/FastRH/wiki/Objetivo-Geral)
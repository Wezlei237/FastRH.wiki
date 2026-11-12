# Backlog do produto – FastRH

Backlog do MVP do FastRH, organizado em épicos e histórias de usuário. Cada história segue o formato "Como [papel], quero [ação], para [benefício]" e tem critérios de aceite verificáveis, que também servem de base para os casos de teste.

Protótipo: [abrir no Figma](https://www.figma.com/design/N2Zttj59N6De2xOTuStXcB/Untitled?node-id=0-1&t=Jvcm8adnyF6QQEZI-1)

Última atualização: 11/11/2026

## Como ler

*Prioridade*

- *P0:* essencial. Sem isso o produto não prova a promessa de fechar a folha no prazo.
- *P1:* importante, mas a primeira demonstração funciona sem.
- *P2:* desejável no MVP.

*Status*

- *Prototipado:* existe no protótipo do Figma.
- *Especificado:* só descrito, ainda sem tela.
- Nenhuma história está implementada até agora.

*Regras de negócio citadas*

- *RN01:* limite de adiantamento (percentual configurável, padrão de 10% do salário).
- *RN02:* domingo com ponto registrado gera folga compensatória.
- *RN03:* saldo de folgas, creditado ao trabalhar o domingo e debitado ao compensar.
- *RN04:* comissão semanal por ranking de vendas.
- *RN05:* horas extras, conforme jornada base, adicional e limites.
- *RN06:* faltas justificadas e injustificadas, escolhidas pelo usuário.

Itens marcados com [confirmar] ou [definir] dependem de decisão do grupo (formato da planilha, critério do ranking de comissão, parâmetros de horas extras e controle de usuário).

## Resumo

- *1. Importação de dados:* 4 histórias (P0: 3, P1: 1)
- *2. Cálculo de jornada:* 4 histórias (P0: 3, P1: 1)
- *3. Comissão:* 3 histórias (P0: 1, P1: 2)
- *4. Domingo trabalhado e folgas:* 3 histórias (P1: 3)
- *5. Faltas e adiantamentos:* 3 histórias (P1: 2, P2: 1)
- *6. Histórico:* 2 histórias (P2: 2)
- *7. Painel e fechamento do período:* 3 histórias (P0: 2, P1: 1)

Total: 22 histórias, sendo 9 P0, 10 P1 e 3 P2.

## Épico 1. Importação de dados

Trazer ponto e vendas para o sistema sem digitação e com validação.

### H1.1 – Importar a planilha de ponto

*Prioridade:* P0 · *Status:* Prototipado

Como analista de RH, quero importar a planilha de ponto, para não digitar horários manualmente.

*Critérios de aceite*

- [ ] Aceita o formato definido [confirmar: .xlsx e/.ou .csv].
- [ ] Coluna obrigatória ausente gera mensagem clara, sem importação parcial silenciosa.
- [ ] Ao final, mostra quantos registros foram lidos e quantos tiveram erro.

*Regra de negócio:* nenhuma específica  
*Tela do protótipo:* Importar planilhas

### H1.2 – Importar a planilha de vendas

*Prioridade:* P0 · *Status:* Prototipado

Como analista de RH, quero importar a planilha de vendas, para calcular a comissão semanal sem digitar.

*Critérios de aceite*

- [ ] Mesmos critérios de validação da H1.1.
- [ ] Vendas ficam associadas ao vendedor e à semana correta.

*Regra de negócio:* RN04  
*Tela do protótipo:* Importar planilhas

### H1.3 – Ver as linhas com erro e o motivo, corrigir e reimportar

*Prioridade:* P0 · *Status:* Prototipado

Como analista de RH, quero ver as linhas com erro e o motivo, corrigir e reimportar, para fechar a importação sem erro.

*Critérios de aceite*

- [ ] Lista cada linha com problema e o motivo.
- [ ] Após a correção, o resumo mostra todos os registros prontos e nenhum erro (ex.: 128 prontos, 0 erros).

*Regra de negócio:* nenhuma específica  
*Tela do protótipo:* Importar planilhas (estado: planilhas corrigidas)

### H1.4 – Baixar um modelo de planilha padrão

*Prioridade:* P1 · *Status:* Prototipado

Como analista de RH, quero baixar um modelo de planilha padrão, para reduzir erro de formato na importação.

*Critérios de aceite*

- [ ] O modelo baixado tem as colunas obrigatórias na ordem esperada e é aceito pela importação sem erro.

*Regra de negócio:* nenhuma específica  
*Tela do protótipo:* Importar planilhas

## Épico 2. Cálculo de jornada

Calcular horas e horas extras e permitir a conferência do resultado.

### H2.1 – Calcular horas trabalhadas

*Prioridade:* P0 · *Status:* Prototipado

Como analista de RH, quero que o sistema calcule as horas trabalhadas por funcionário, para não pagar valor errado.

*Critérios de aceite*

- [ ] O resultado confere com casos de teste de valor esperado conhecido.
- [ ] Mesma entrada gera sempre a mesma saída.

*Regra de negócio:* RN05  
*Tela do protótipo:* Horas do período

### H2.2 – Calcular horas extras

*Prioridade:* P0 · *Status:* Prototipado

Como analista de RH, quero que o sistema calcule as horas extras, para pagar o adicional correto.

*Critérios de aceite*

- [ ] Aplica jornada base, adicional e limites [definir os parâmetros].
- [ ] Confere com os casos de teste de horas extras.

*Regra de negócio:* RN05  
*Tela do protótipo:* Horas do período

### H2.3 – Ver horas e extras por funcionário e abrir o detalhe de cada um

*Prioridade:* P0 · *Status:* Prototipado

Como analista de RH, quero ver horas e extras por funcionário e abrir o detalhe de cada um, para conferir como o número foi calculado.

*Critérios de aceite*

- [ ] Lista nome, horas e extras, com filtro Semana/Mês.
- [ ] Linha com inconsistência (ex.: ponto faltando) é destacada com alerta.
- [ ] Ao abrir a linha, mostra o detalhe diário.

*Regra de negócio:* RN05  
*Tela do protótipo:* Horas do período

### H2.4 – Confirmar o cálculo do período

*Prioridade:* P1 · *Status:* Prototipado

Como analista de RH, quero confirmar o cálculo do período, para registrar que a conferência foi feita.

*Critérios de aceite*

- [ ] Ao confirmar, o status da etapa no painel passa para ok e o usuário volta ao painel.

*Regra de negócio:* nenhuma específica  
*Tela do protótipo:* Horas do período

## Épico 3. Comissão

Calcular e conferir a comissão semanal por ranking de vendas.

### H3.1 – Calcular comissão por ranking semanal

*Prioridade:* P0 · *Status:* Prototipado

Como analista de RH, quero que o sistema calcule a comissão por ranking semanal de vendas, para pagar o incentivo comercial com agilidade e precisão.

*Critérios de aceite*

- [ ] Posição e comissão de cada vendedor conferem com casos de teste.
- [ ] [Definir o critério exato do ranking: faixas por posição, percentual sobre vendas ou outro.].

*Regra de negócio:* RN04  
*Tela do protótipo:* Comissão semanal

### H3.2 – Consultar o ranking e a comissão de qualquer semana

*Prioridade:* P1 · *Status:* Prototipado

Como analista de RH, quero consultar o ranking e a comissão de qualquer semana, para conferir os valores antes de pagar.

*Critérios de aceite*

- [ ] Setas trocam a semana exibida.
- [ ] Mostra posição, vendedor, vendas, comissão e total da semana.
- [ ] Ao abrir um vendedor, mostra as vendas da semana.

*Regra de negócio:* RN04  
*Tela do protótipo:* Comissão semanal

### H3.3 – Aprovar as comissões da semana

*Prioridade:* P1 · *Status:* Prototipado

Como gerente de RH, quero aprovar as comissões da semana, para marcar a semana como conferida.

*Critérios de aceite*

- [ ] Ao aprovar, a semana fica marcada como conferida, a operação entra no histórico e o usuário volta ao painel.

*Regra de negócio:* RN04  
*Tela do protótipo:* Comissão semanal

## Épico 4. Domingo trabalhado e folgas

Gerar a folga compensatória de domingo trabalhado e controlar o saldo.

### H4.1 – Gerar folga compensatória por domingo trabalhado

*Prioridade:* P1 · *Status:* Prototipado

Como analista de RH, quero que o sistema identifique domingos trabalhados e gere a folga compensatória, para cumprir a regra trabalhista sem depender de memória.

*Critérios de aceite*

- [ ] Todo domingo com ponto registrado gera um crédito de folga e o selo "Folga gerada".
- [ ] Domingo sem ponto não gera crédito.

*Regra de negócio:* RN02  
*Tela do protótipo:* Domingos e folgas

### H4.2 – Ver o saldo de folgas de cada funcionário

*Prioridade:* P1 · *Status:* Prototipado

Como analista de RH, quero ver o saldo de folgas de cada funcionário, para saber quem tem folga a compensar.

*Critérios de aceite*

- [ ] O saldo aumenta ao gerar folga e diminui ao registrar a folga usada.
- [ ] Lista por funcionário, com a quantidade.

*Regra de negócio:* RN03  
*Tela do protótipo:* Domingos e folgas (aba Saldo)

### H4.3 – Registrar a folga usada

*Prioridade:* P1 · *Status:* Prototipado

Como analista de RH, quero registrar a folga usada, para manter o saldo correto.

*Critérios de aceite*

- [ ] Escolhe funcionário e data, reduz o saldo em 1, impede usar folga sem saldo e volta ao painel atualizado.

*Regra de negócio:* RN03  
*Tela do protótipo:* Domingos e folgas (estado: folga registrada, saldo após uso)

## Épico 5. Faltas e adiantamentos

Lançar faltas e adiantamentos com validação e limite.

### H5.1 – Lançar falta justificada, injustificada ou suspensão em um fluxo próprio

*Prioridade:* P2 · *Status:* Prototipado

Como analista de RH, quero lançar falta justificada, injustificada ou suspensão em um fluxo próprio, para ter clareza e padronização.

*Critérios de aceite*

- [ ] Funcionário, data e tipo são obrigatórios; sem eles mostra "Selecione um funcionário e uma data para salvar".
- [ ] O tipo é escolhido pelo usuário.
- [ ] Motivo é opcional.
- [ ] Anexo de atestado opcional [confirmar se entra no MVP].
- [ ] Ao salvar, volta ao painel atualizado.

*Regra de negócio:* RN06  
*Tela do protótipo:* Lançar falta (estados: validação, justificada, injustificada, suspensão, falta salva)

### H5.2 – Registrar adiantamento salarial

*Prioridade:* P1 · *Status:* Prototipado

Como analista de RH, quero registrar adiantamento salarial, para garantir que o valor entre na folha.

*Critérios de aceite*

- [ ] Ao escolher o funcionário, mostra o salário e o limite calculado (ex.: salário R$ 1.000,00, limite R$ 100,00).
- [ ] Valor dentro do limite é aceito (ex.: R$ 80,00); acima do limite, o botão Salvar fica bloqueado e a mensagem explica o motivo.
- [ ] Ao salvar, volta ao painel.

*Regra de negócio:* RN01  
*Tela do protótipo:* Adiantamento (estados: dentro do limite, adiantamento salvo)

### H5.3 – Definir a porcentagem máxima de adiantamento da empresa

*Prioridade:* P1 · *Status:* Especificado

Como gerente de RH, quero definir a porcentagem máxima de adiantamento da empresa, para adequar o limite à política da empresa.

*Critérios de aceite*

- [ ] Percentual configurável, com padrão de 10% do salário.
- [ ] A validação do adiantamento usa o percentual configurado.
- [ ] Alteração fica registrada no histórico.

*Regra de negócio:* RN01  
*Tela do protótipo:* Não prototipada

## Épico 6. Histórico

Registrar e consultar todas as operações, para auditoria.

### H6.1 – Consultar o histórico de operações com busca e filtros

*Prioridade:* P2 · *Status:* Prototipado

Como gerente de RH, quero consultar o histórico de operações com busca e filtros, para responder a uma auditoria ou contestação.

*Critérios de aceite*

- [ ] Busca por funcionário ou ação.
- [ ] Filtros por tipo, período e funcionário.
- [ ] Lista em ordem do mais recente para o mais antigo.

*Regra de negócio:* nenhuma específica  
*Tela do protótipo:* Histórico

### H6.2 – Abrir o detalhe de uma operação

*Prioridade:* P2 · *Status:* Prototipado

Como gerente de RH, quero abrir o detalhe de uma operação, para saber o que foi feito, quando e por quem.

*Critérios de aceite*

- [ ] Cada operação registra ação, data e hora e responsável (usuário RH ou sistema) [confirmar se há controle de usuário no MVP].
- [ ] Operações automáticas, como folga gerada, aparecem como feitas pelo sistema.

*Regra de negócio:* nenhuma específica  
*Tela do protótipo:* Histórico

## Épico 7. Painel e fechamento do período

Acompanhar o fechamento do período e concluí-lo.

### H7.1 – Abrir o painel do período em aberto

*Prioridade:* P0 · *Status:* Prototipado

Como analista de RH, quero abrir o painel do período em aberto, para saber em que ponto está o fechamento.

*Critérios de aceite*

- [ ] Mostra o período, o percentual de conclusão e o status de cada etapa (ponto, vendas, faltas, adiantamentos) como ok ou pendente.
- [ ] Sem período aberto, mostra estado vazio com botão para abrir período.

*Regra de negócio:* nenhuma específica  
*Tela do protótipo:* Painel inicial

### H7.2 – Continuar o fechamento a partir da próxima etapa pendente

*Prioridade:* P0 · *Status:* Prototipado

Como analista de RH, quero continuar o fechamento a partir da próxima etapa pendente, para não esquecer nenhuma etapa.

*Critérios de aceite*

- [ ] O botão Continuar fechamento leva à próxima etapa pendente.
- [ ] Tocar em um item do checklist abre a tela daquela etapa.
- [ ] Os atalhos levam a Faltas, Adiantamento, Domingos e folgas e Comissão.

*Regra de negócio:* nenhuma específica  
*Tela do protótipo:* Painel inicial (estados: falta salva, adiantamento salvo, folga registrada)

### H7.3 – Fechar o período

*Prioridade:* P1 · *Status:* Especificado

Como gerente de RH, quero fechar o período, para encerrar a folha com tudo conferido.

*Critérios de aceite*

- [ ] Só permite fechar com todas as etapas ok.
- [ ] Após fechar, o painel mostra o período fechado e o fechamento entra no histórico.

*Regra de negócio:* nenhuma específica  
*Tela do protótipo:* Painel inicial

## Revisão do backlog

O backlog é revisado após cada rodada de testes com usuários: histórias novas entram, as que não fizerem sentido saem e as prioridades são reordenadas conforme o que for aprendido.
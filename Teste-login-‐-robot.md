*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir Tela de Cadastro
Suite Teardown    Fechar Navegador

*** Variables ***
${URL}                 http://localhost:3000/cadastro
${BROWSER}             chrome

${INPUT_NOME}          id=nome
${INPUT_EMAIL}         id=email
${INPUT_SENHA}         id=senha
${INPUT_CONFIRMAR}     id=confirmarSenha
${BOTAO_CADASTRAR}     id=btnCadastrar
${MENSAGEM}            id=mensagem

*** Test Cases ***


CT01 - Deve realizar cadastro com dados válidos
    Informar Nome             João Silva
    Informar Email            joao@email.com
    Informar Senha            12345678
    Confirmar Senha           12345678
    Clicar Em Cadastrar
    Validar Mensagem          Cadastro realizado com sucesso







CT02 - Deve validar nome obrigatório
    Informar Nome
    Informar Email            joao@email.com
    Informar Senha            12345678
    Confirmar Senha           12345678
    Clicar Em Cadastrar
    Validar Mensagem          Nome obrigatório



CT03 - Deve validar email inválido
    Informar Nome             João Silva
    Informar Email            joaoemail.com
    Informar Senha            12345678
    Confirmar Senha           12345678
    Clicar Em Cadastrar
    Validar Mensagem          Email inválido



CT04 - Deve validar senha obrigatória
    Informar Nome             João Silva
    Informar Email            joao@email.com
    Informar Senha
    Confirmar Senha
    Clicar Em Cadastrar
    Validar Mensagem          Senha obrigatória



CT05 - Deve validar confirmação de senha
    Informar Nome             João Silva
    Informar Email            joao@email.com
    Informar Senha            12345678
    Confirmar Senha           87654321
    Clicar Em Cadastrar
    Validar Mensagem          Senhas diferentes



*** Keywords ***
Abrir Tela de Cadastro
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Informar Nome
    [Arguments]    ${nome}=${EMPTY}
    Input Text     ${INPUT_NOME}    ${nome}

Informar Email
    [Arguments]    ${email}=${EMPTY}
    Input Text     ${INPUT_EMAIL}    ${email}

Informar Senha
    [Arguments]    ${senha}=${EMPTY}
    Input Password    ${INPUT_SENHA}    ${senha}

Confirmar Senha
    [Arguments]    ${confirmacao}=${EMPTY}
    Input Password    ${INPUT_CONFIRMAR}    ${confirmacao}

Clicar Em Cadastrar
    Click Button    ${BOTAO_CADASTRAR}

Validar Mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM}    ${mensagem}

Fechar Navegador
    Close Browser
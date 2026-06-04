*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir Tela de Login
Suite Teardown    Fechar Navegador

*** Variables ***
${URL}                http://localhost:3000/login
${BROWSER}            chrome

${INPUT_EMAIL}        id=email
${INPUT_SENHA}        id=senha
${BOTAO_ENTRAR}       id=btnEntrar
${MENSAGEM}           id=mensagem

*** Test Cases ***
CT01 - Deve realizar login com dados válidos
Informar Email    [[usuario@fastrh.com](mailto:usuario@fastrh.com)](mailto:usuario@fastrh.com)
Informar Senha    123456
Clicar Em Entrar
Validar Mensagem    Login realizado com sucesso

CT02 - Deve validar email obrigatório
Informar Email
Informar Senha    123456
Clicar Em Entrar
Validar Mensagem    Email obrigatório

CT03 - Deve validar senha obrigatória
Informar Email    [[usuario@fastrh.com](mailto:usuario@fastrh.com)](mailto:usuario@fastrh.com)
Informar Senha
Clicar Em Entrar
Validar Mensagem    Senha obrigatória

CT04 - Deve validar credenciais inválidas
Informar Email    [[usuario@fastrh.com](mailto:usuario@fastrh.com)](mailto:usuario@fastrh.com)
Informar Senha    senhaErrada
Clicar Em Entrar
Validar Mensagem    Credenciais inválidas

*** Keywords ***
Abrir Tela de Login
Open Browser    ${URL}    ${BROWSER}
Maximize Browser Window

Informar Email
[Arguments]    ${email}=${EMPTY}
Input Text    ${INPUT_EMAIL}    ${email}

Informar Senha
[Arguments]    ${senha}=${EMPTY}
Input Password    ${INPUT_SENHA}    ${senha}

Clicar Em Entrar
Click Button    ${BOTAO_ENTRAR}

Validar Mensagem
[Arguments]    ${mensagem}
Element Text Should Be    ${MENSAGEM}    ${mensagem}

Fechar Navegador
Close Browser
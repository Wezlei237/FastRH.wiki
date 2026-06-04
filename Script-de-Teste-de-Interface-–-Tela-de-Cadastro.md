Arquivo: tests/cadastro.spec.js

describe('Tela de Cadastro', () => {

  it('Deve exibir erro quando a senha possuir menos de 8 caracteres', () => {
    cy.visit('/cadastro');

    cy.get('#nome').type('Ana Silva');
    cy.get('#email').type('usuario@fastrh.com');
    cy.get('#senha').type('1234567');

    cy.get('#btnCadastrar').click();

    cy.contains('Senha deve possuir no mínimo 8 caracteres');
  });

  it('Deve realizar cadastro com dados válidos', () => {
    cy.visit('/cadastro');

    cy.get('#nome').type('Ana Silva');
    cy.get('#email').type('usuario@fastrh.com');
    cy.get('#senha').type('12345678');

    cy.get('#btnCadastrar').click();

    cy.contains('Cadastro realizado com sucesso');
  });

});
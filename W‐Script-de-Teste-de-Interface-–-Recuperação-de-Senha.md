Arquivo: tests/recuperacaoSenha.spec.js

describe('Tela de Recuperação de Senha', () => {

  it('Deve exibir erro quando o campo e-mail estiver vazio', () => {
    cy.visit('/recuperar-senha');

    cy.get('#btnRecuperar').click();

    cy.contains('Campo obrigatório');
  });

  it('Deve exibir erro para e-mail inválido', () => {
    cy.visit('/recuperar-senha');

    cy.get('#email').type('usuarioemail.com');
    cy.get('#btnRecuperar').click();

    cy.contains('E-mail inválido');
  });

  it('Deve informar usuário não encontrado', () => {
    cy.visit('/recuperar-senha');

    cy.get('#email').type('naocadastrado@fastrh.com');
    cy.get('#btnRecuperar').click();

    cy.contains('Usuário não encontrado');
  });

  it('Deve enviar link de recuperação para e-mail válido', () => {
    cy.visit('/recuperar-senha');

    cy.get('#email').type('usuario@fastrh.com');
    cy.get('#btnRecuperar').click();

    cy.contains('Link enviado com sucesso');
  });

});
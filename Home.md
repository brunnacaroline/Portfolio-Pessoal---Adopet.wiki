```gherkin
Feature: Testes Funcionais do Sistema Adopet

  # Funcionalidade: Login

  Scenario: Exibir toast vermelho ao ocorrer erro no site
    Given que o site retorna um erro inesperado
    When o usuário estiver navegando
    Then deve ser exibido um toast com a cor vermelha
    And a mensagem de erro correspondente deve ser exibida

  Scenario: Login com credenciais válidas
    Given que o usuário informa um e-mail válido
    And informa uma senha válida
    When clicar no botão de login
    Then o site deve redirecionar o usuário para a tela de login

  Scenario: Login com credenciais inválidas ou vazias
    Given que o usuário informa um e-mail ou senha inválidos ou vazios
    When clicar no botão de login
    Then o sistema deve exibir a mensagem de erro “Usuário ou senha inválidos, tente novamente”

  Scenario: Bloqueio após múltiplas tentativas inválidas
    Given que o usuário informa credenciais inválidas
    When realizar 3 tentativas consecutivas de login
    Then o sistema deve bloquear o usuário

  Scenario: Troca de senha com usuário válido
    Given que o usuário acessa o campo “lembrar senha”
    And informa um usuário válido
    When confirmar a solicitação de troca de senha
    Then o sistema deve permitir a troca de senha

  # Funcionalidade: Organização do projeto

  Scenario: Separar projeto web e API
    Given que o projeto está em desenvolvimento
    When for realizada a organização dos arquivos
    Then deve existir uma nova pasta separando o projeto web da API

  # Funcionalidade: Adoção de pets

  Scenario: Escolher um pet para adoção
    Given que o usuário está na tela de adoção
    When clicar na foto de um pet
    Then o sistema deve permitir a escolha do pet

  Scenario: Retornar informações do pet escolhido
    Given que o usuário clicou na foto de um pet
    When o sistema processar a escolha
    Then deve retornar um objeto com todas as informações do pet escolhido

  Scenario: Tentar adoção sem escolher pet
    Given que o usuário está na tela de adoção
    When clicar em “adotar” sem escolher um pet
    Then o sistema deve exibir a mensagem de erro “pet não escolhido, deseja continuar essa ação”

  Scenario: Mensagem de sucesso após adoção
    Given que o usuário escolheu um pet
    And clicou em “adotar”
    When o sistema confirmar a adoção
    Then deve exibir a mensagem “A Adopet Brunna fica feliz em telo junto nessa jornada Não compre, Adote”
```

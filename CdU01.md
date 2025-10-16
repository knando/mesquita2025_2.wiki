## Caso de uso 01: Fazer login ### 

Descrição: Este caso de uso descreve as operações de criação, visualização, edição e desativação de cadastros de alunos e colaboradores.

Ator principal: Administrador

### Fluxo principal
1. Administrador abre o sistema 
2. Sistema solicita acesso (nome de usuário e senha)
3. Administrador informar suas credenciais  [A01]
4. Sistema valida login [E01]
5. Sistema exibe o menu inicial

### Fluxos alternativos
##### A01
1. No passo 3 do fluxo principal o ator seleciona a opção “Esqueci minha senha”;
2. O sistema envia e-mail para redefinição caso o ator esteja cadastrado e retorna mensagem indicando o envio de e-mail.

### Fluxos de exceção
##### E01
1. No passo 4 do fluxo principal foi identificado pelo sistema algum dado inválido;
2. O sistema exibe mensagem de erro sem especificar qual dado está incorreto e retorna ao passo 2 do fluxo principal.

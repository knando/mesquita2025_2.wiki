## Caso de uso 01: Fazer login ### 

Descrição: Este caso de uso descreve as operações de autenticação de usuários no sistema, permitindo que eles realizem o login por meio da inserção de suas credenciais (usuário e senha).  
Ator principal: Usuário

### Fluxo principal
1. Usuário abre o sistema 
2. Sistema solicita acesso (nome de usuário e senha) [I01]
3. Usuário informa suas credenciais [A01]
4. Sistema valida login e exibe o menu inicial [E01]

### Fluxos alternativos
##### A01
1. No passo 3 do fluxo principal o ator seleciona a opção “Esqueci minha senha”;
2. O sistema envia e-mail para redefinição caso o ator esteja cadastrado e retorna mensagem indicando o envio de e-mail.

### Fluxos de exceção
##### E01
1. No passo 4 do fluxo principal foi identificado pelo sistema algum dado inválido;
2. O sistema exibe mensagem de erro sem especificar qual dado está incorreto e retorna ao passo 2 do fluxo principal.

### Interfaces
##### I01
<img width="895" height="447" alt="image" src="https://github.com/user-attachments/assets/3e61d3c0-4d4d-4bd7-8839-0a55a286e47b" />


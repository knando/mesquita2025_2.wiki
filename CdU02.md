## Caso de uso 02: Gerenciar Usuários ### 

Descrição: Este caso de uso descreve as operações de criação, visualização, edição e desativação de cadastros de usuários.  
Ator principal: Administrador  
Pré condições: O ator deve estar autenticado no sistema.  
Pós condições: O cadastro é criado, visualizado, atualizado ou desativado conforme a operação escolhida. O sistema mantém o registro da data e do responsável pela última alteração.


### Fluxo Principal
1. Ator autenticado abre o sistema;
2. Sistema exibe o menu inicial com lista de usuários e critérios de pesquisa (nome, cargo, ID de usuário, status (ativo/inativo))  [I01];
3. Ator preenche critérios de pesquisa de usuário; [A01]
4. Sistema exibe os registros correspondentes com informações básicas; [E02].
5. Ator seleciona a opção visualização de um registro; [A02] [A03].
6. Sistema exibe o registro correspondente com informações completas [I03].


### Fluxos alternativos
##### A01 - Inserir Cadastro
1. No passo 3 o Ator seleciona Inserir cadastro; 
2. Sistema exibe um formulário com os campos obrigatórios (nome,data de nascimento, endereço, cargo, ID de usuário, status; (ativo/inativo)) [I02]
3. Ator preenche os dados e confirma; [E01]
4. Sistema valida as informações e cria o novo cadastro e o exibe;  [I03]

##### A02 – Editar Cadastro
1. No passo 5 Ator seleciona a opção Editar cadastro;
2. Sistema exibe o registro selecionado; [I02]
5. Ator edita os dados necessários e confirma; [E01] 
6. Sistema valida e atualiza o cadastro e o exibe; [I03]

##### A03 – Desativar Cadastro
1. No passo 5 o Ator seleciona a opção Desativar cadastro;
2. Sistema e exibe o registro selecionado com uma janela de confirmação de desativação de cadastro; 
3. Ator confirma a desativação;
4. Sistema altera o status do cadastro para inativo e o caso de uso se encerra.




### Fluxos de Exceção
##### E01 – Dados obrigatórios incompletos
1. No passo 3 o Ator não preenche todos os campos obrigatórios ao inserir/editar cadastro
2. O sistema emite alerta e retorna ao passo 3.
##### E02 – Filtros de busca não correspondem a um usuário
1. No passo 3 o usuário preenche os filtros com dados que não correspondem a um usuário;
2. O sistema informa “Nenhum cadastro encontrado” e retorna ao passo 3.



### Interfaces
##### I01 Tela de Menu Inicial
<img width="816" height="363" alt="image" src="https://github.com/user-attachments/assets/108f003b-8746-4f12-b117-bf05079ab730" />

Descrição visual da página: visão geral dos usuários cadastrados, com acesso ao filtro de pesquisa por  nome, cargo, ID de usuário, status (ativo/inativo).
##### I02 Tela de Formulário de Cadastro

Descrição visual da página: criação e edição de cadastros de usuários, com campos obrigatórios identificados e validação dos dados.
##### I03 Tela de Detalhes do Cadastro

Descrição visual da página: mostrar informações completas dos usuários selecionados, histórico de alterações, com registro de data, usuário responsável e tipo de modificação realizada.





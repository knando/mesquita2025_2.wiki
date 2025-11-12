## Caso de uso 03: Gerenciar Alunos ###

Descrição: Este caso de uso descreve as operações de criação, visualização, edição e desativação de cadastros de alunos.  
Ator principal: Secretário  
Pré condições: O ator deve estar autenticado no sistema.  
Pós condições: O cadastro é criado, visualizado, atualizado ou desativado conforme a operação escolhida. O sistema mantém o registro da data e do responsável pela última alteração.  


### Fluxo principal
1. Ator autenticado abre o sistema;
2. Sistema exibe o menu inicial com lista de alunos e critérios de pesquisa [I01];
3. Ator preenche critérios de pesquisa do aluno [A01];
4. Sistema exibe os registros correspondentes com informações básicas [E02];
5. Ator seleciona a opção visualização de um registro [A02] [A03];
6. Sistema exibe o registro correspondente com informações completas [I03].


### Fluxos alternativos
##### A01 - Inserir Cadastro
1. No passo 3 o Ator seleciona Inserir cadastro; 
2. Sistema exibe um formulário com os campos obrigatórios [I02]
3. Ator preenche os dados e confirma [E01];
4. Sistema valida as informações e cria o novo cadastro e retorna ao passo 6 do fluxo principal.


##### A02 – Editar Cadastro
1. No passo 5 Ator seleciona a opção Editar cadastro;
2. Sistema exibe o registro selecionado [I02];
5. Ator edita os dados necessários e confirma [E01]; 
6. Sistema valida e atualiza o cadastro e retorna ao passo 6 do fluxo principal.


##### A03 – Desativar Cadastro
1. No passo 5 o Ator seleciona a opção desativar cadastro;
2. Sistema e exibe o registro selecionado com uma janela de confirmação de desativação de cadastro; 
3. Ator confirma a desativação;
4. Sistema altera o status do cadastro para inativo e confirma alteração [I03].


### Fluxos de Exceção
##### E01 – Dados obrigatórios incompletos
1. No passo 3 o Ator não preenche todos os campos obrigatórios ao inserir/editar cadastro
2. O sistema emite alerta e retorna ao passo 3.

##### E02 – Filtros de busca não correspondem a um usuário
1. No passo 3 o usuário preenche os filtros com dados que não correspondem a um usuário;
2. O sistema informa “Nenhum cadastro encontrado” e retorna ao passo 3.


### Interfaces
#### I01: Tela de Menu Inicial
<img width="1014" height="436" alt="image" src="https://github.com/user-attachments/assets/77daba21-3fc9-4d4e-b34c-29218efef17f" /><br>
Descrição visual da página: visão geral dos alunos cadastrados, com acesso ao filtro de pesquisa por  nome, matricula, status (ativo/inativo).

#### I02: Tela de Formulário de Cadastro  
Descrição visual da página: criação e edição de cadastros de alunos, com campos obrigatórios identificados e validação dos dados. Campos: nome do aluno, data de nascimento, endereço, matricula, status (ativo/inativo).
#### I03: Tela de Detalhes do Cadastro  
Descrição visual da página: mostrar informações completas dos alunos selecionados, histórico de alterações, com registro de data, usuário responsável e tipo de modificação realizada.
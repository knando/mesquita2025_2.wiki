### Caso de uso 06: Gerenciar disciplinas

Descrição: Este caso de uso descreve as operações de criação, consulta, edição e desativação de disciplinas no sistema.

Ator principal: Secretário(a)

Pré-condições: O ator deve estar autenticado no sistema.

### Fluxo principal:
Ator acessa o menu principal e seleciona a opção “Gerenciar disciplinas”.


1. Sistema exibe uma lista com todas as disciplinas cadastradas e botões para Adicionar, Editar e Desativar [I01].


2. Ator seleciona Adicionar disciplina [A01][A02].


3. Sistema exibe formulário para cadastro com campos como Nome da disciplina, Carga horária, Professor responsável e Código identificador.


4. Ator preenche os campos e confirma a operação.


5. Sistema registra a nova disciplina e atualiza a lista principal com sucesso [E01].


### Fluxos alternativos:
####  A01
1. No passo 2, ator seleciona Editar disciplina.


2. Sistema exibe formulário com os dados atuais da disciplina escolhida.


3. Ator altera as informações necessárias e confirma.


4. Sistema atualiza os dados e retorna mensagem de sucesso [E01].


#### A02
1. No passo 3, ator seleciona Desativar disciplina.


2. Sistema solicita confirmação de desativação.


3. Ator confirma.


4. Sistema desativa o registro da base de dados e atualiza a lista.


### Fluxos de exceção:
#### E01
1. O sistema identifica que algum campo obrigatório está vazio ou em formato inválido, exibe mensagem de erro e retorna ao passo anterior.


### Interface (I01):
Tabela listando disciplinas com colunas Código, Nome, Professor responsável e Carga horária.

Botões Adicionar, Editar e desativar no topo da tabela.
<img width="1283" height="515" alt="image" src="https://github.com/user-attachments/assets/fb208d81-d5a4-46d4-878b-1dded05de41a" />





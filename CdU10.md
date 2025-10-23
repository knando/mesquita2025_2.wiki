### Caso de uso 10: Gerenciar mensalidades 

Descrição: Este caso de uso descreve as operações de consulta, inserção e pagamentos de mensalidades dos alunos.

Ator principal: Secretário(a)

Pré-condições: Ator tem que estar autenticado no sistema e acessar os dados de um aluno (CdU03).

### Fluxo principal

1. Ator clica na opção de mensalidades;

2. Sistema exibe a aba mensalidades [I01] e mostra 4 botões. As opções seguirão essa respectiva ordem: Inserir pagamento, pagos, vencidos e a vencer;

3. Ator clica no botão de boletos pagos [A01][A02][A03];

4. Sistema exibe uma tabela dos boletos pagos em ordem cronológica;

5. Ator clica em algum boleto dentro da tabela pagos;

4. Sistema exibe a segunda via do boleto clicado [I02];


### Fluxos alternativos
#### A01
1. Na etapa 3 o ator clica no botão inserir pagamentos;

2. Sistema gera um boleto do aluno que está sendo consultado atualmente e com base nos dados de cobrança no banco de dados é gerado um novo boleto e o insere na tabela de a vencer, o boleto gerado segue a ordem cronológica dos boletos anteriores, nesta aba haverá um botão voltar no canto superior esquerdo [E01];

#### A02
1. Na etapa 3 o ator clica no botão de boletos vencidos;

2. Sistema exibe uma tabela dos boletos vencidos em ordem cronológica;

3. Ator clica em algum boleto dentro da tabela vencidos;

4. Sistema retorna uma tabela com os boletos vencidos do aluno sendo consultado atualmente, haverá um botão para enviar uma mensagem scriptada de cobrança por E-mail;

#### A03
1. Na etapa 3 o ator clica no botão boletos a vencer;

2. Sistema retorna uma tabela com os boletos a vencer do aluno sendo consultado atualmente, haverá como clicar em algum dos boletos e sistema exibe uma tela com o boleto para pagar;
## Fluxos de exceção
#### E01
1. No passo 2 o sistema identifica que o aluno em questão está desativado e exibe erro...;

## Interfaces
#### I01
A aba mensalidades possui quatro inputs para pesquisa com as respectivas opções de consulta: Matrícula, Curso, Turno e Semestre, abaixo dos inputs deverá ter um espaçamento pois será mostrado uma lista com os alunos com boletos vencidos essa lista terá um limite de 10 pessoas para serem exibidas;

#### I02
Na etapa 4 será exibida estas informações do aluno: nome, matrícula, curso, turno e semestre, abaixo dos dados será exibida uma lista com 4 botões nessa respectiva ordem Inserir pagamento, pagos, vencidos e a vencer.

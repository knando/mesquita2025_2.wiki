### Caso de uso 10: Gerenciar mensalidades 

Descrição: Este caso de uso descrever as operações de consulta, inserção e pagamentos de mensalidades dos alunos.

Ator principal: Secretário(a)

Pré-condições: Ator tem que estar autenticado no sistema.

### Fluxo principal

1. Ator  clica na opção de mensalidades.

2. Sistema redireciona o ator para a aba mensalidades, dentro da aba mensalidades haverá 4 opções de consulta[I01] sendo possível consultar 1 ou mais opções.

3. Ator faz a digitação em 1 das opções ou mais para realizar a consulta[E01].

4. Sistema faz a consulta das informações inseridas e exibe os dados do aluno[I02], e mostra 4 botões as opções seguirão essa respectiva ordem: Inserir pagamento, pagos, vencidos e a vencer.[A01][A02][A03][A04]

### Fluxos alternativos
#### A01
1. Na etapa 4 o ator clica no botão inserir pagamentos.

2. Sistema gera um boleto do aluno que está sendo consultado atualmente e com base nos dados de cobrança no banco de dados é gerado um novo boleto e o insere na tabela de a vencer, o boleto gerado segue a ordem cronológica dos boletos anteriores, nesta aba haverá um botão voltar no canto superior esquerdo.

#### A02
1. Na etapa 4 o ator clica no botão de boletos pagos.

2. Sistema exibe uma tabela dos boletos pagos em ordem cronológica.

3. Ator clica em algum boleto dentro da tabela pagos.

4. Sistema redireciona o ator para uma aba com a segunda via do boleto clicado, nesta aba haverá um botão voltar no canto superior esquerdo  para que o ator possa voltar para tela anterior

#### A03
1. Na etapa 4 o ator clica no botão boletos a vencer.

2. Sistema retorna uma tabela com os boletos vencidos do aluno sendo consultado atualmente, haverá um botão para enviar uma mensagem scriptada de cobrança por E-mail.

## Fluxos de exceção
#### E01
1. Caso o ator insira algum dado invalido sistema vai retornar uma mensagem dizendo que foi inserido um dado invalido

## Interface
#### I01
1. Na etapa 2 devera ter quatro inputs para pesquisa com as respectivas opções de consulta: Matrícula, Curso, Turno e Semestre, abaixo dos inputs deverá ter um espaçamento pois será mostrado uma lista com os alunos com boletos vencidos essa lista terá um limite de 10 pessoas para serem exibidas

#### I02
1. Na etapa 4 será exibida estas informações do aluno: nome, matrícula, curso, turno e semestre, abaixo dos dados será exibida uma lista com 4 botões nessa respectiva ordem Inserir pagamento, pagos, vencidos e a vencer.

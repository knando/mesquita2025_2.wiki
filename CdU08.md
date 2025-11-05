### Caso de uso 08: Consultar histórico

Descrição: Este caso de uso descreve o processo pelo qual o aluno pode consultar seu histórico escolar, incluindo disciplinas cursadas, notas, frequência e situação final.

Ator principal: Aluno

Pré-condições: O ator deve estar autenticado no sistema.

### Fluxo principal:
1. Aluno acessa o menu principal e seleciona a opção “Consultar histórico”.

 
2. Sistema exibe uma tela com campos para filtrar o histórico por semestre ou ano letivo [I01].


3. Aluno seleciona o filtro desejado e confirma [A01].


4. Sistema recupera as informações do banco de dados e exibe uma tabela com as disciplinas, notas, frequência e situação final (Aprovado/Reprovado) [E01].


5. Aluno seleciona a opção Imprimir histórico;


6. Sistema gera um arquivo PDF com cabeçalho institucional e dados do aluno, permitindo download ou impressão.


### Fluxos alternativos:
#### A01
1. No passo 3 aluno não utiliza filtros e solicita visualizar histórico completo.


2. Sistema retorna todas as disciplinas cursadas desde o ingresso no curso.


### Fluxos de exceção:
#### E01
1. Caso não existam dados no período selecionado, o sistema exibe mensagem “Nenhum registro encontrado” e retorna à tela de filtros.


### Interface (I01):
Campos de seleção: Ano, Semestre e botão Buscar.

Tabela com colunas Disciplina, Nota, Frequência, Situação.

Botão Gerar PDF no canto superior direito
<img width="953" height="411" alt="image" src="https://github.com/user-attachments/assets/b2b3ab15-681b-4e90-b621-fdf44cbc078e" />


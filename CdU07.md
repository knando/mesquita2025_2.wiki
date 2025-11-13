### Caso de uso 07: Gerenciar mensalidades 

Descrição: Este caso de uso descreve as operações de consulta, inserção e pagamentos de mensalidades dos alunos.  
Ator principal: Secretário(a)  
Pré-condições: Ator tem que estar autenticado no sistema e acessar os dados de um aluno (CdU03).  

### Fluxo principal

1. Ator clica na opção de mensalidades;  
2. Sistema exibe a aba mensalidades [I01];  
3. Ator clica no botão de boletos pagos [A01][A02][A03];  
4. Sistema exibe uma tabela dos boletos pagos em ordem cronológica;  
5. Ator clica em algum boleto dentro da tabela pagos;  
6. Sistema exibe a segunda via do boleto clicado;  

### Fluxos alternativos
#### A01
1. Na etapa 3 o ator clica no botão inserir pagamentos;  
2. Sistema exibe uma tela com opções de data de vencimento [E01];  
3. Ator seleciona uma das datas disponíveis;  
4. Sistema gera um boleto do aluno seguindo a ordem cronológica dos boletos anteriores.  

#### A02
1. Na etapa 3 o ator clica no botão de boletos vencidos;  
2. Sistema exibe uma tabela dos boletos vencidos em ordem cronológica;  
3. Ator clica em algum boleto dentro da tabela vencidos;  
4. Sistema retorna dados do boleto vencido;  
5. Ator clica em cobrar;  
6. Sistema envia e=mail de cobrança para o e-mail presente no cadastro do aluno.  

#### A03
1. Na etapa 3 o ator clica no botão boletos a vencer;  
2. Sistema retorna uma tabela com os boletos a vencer;  
3. Ator clica em um dos boletos;  
4. Sistema exibe uma tela com o boleto para impressão ou envio por e-mail;  

## Fluxos de exceção
#### E01
1. No passo 2 o sistema identifica que o aluno em questão está desativado, exibe erro e retorna ao passo 2 do fluxo principal.  

## Interfaces

#### I01
<img width="574" height="481" alt="image" src="https://github.com/user-attachments/assets/2e1925ed-cef1-4e28-9ea6-22c563e58ca4" /><br>
by Begnis  
Será exibida estas informações do aluno: nome, matrícula, curso, turno e semestre, acima dos dados é exibida uma lista com 4 botões nessa respectiva ordem: pagos, vencidas, a vencer e gerar pagamento.  

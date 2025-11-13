### Caso de uso 06: Consultar mensalidades 

Descrição: Este caso de uso descreve as operações de consulta e pagamentos de mensalidades dos alunos.  
Ator principal: Aluno(a)  
Pré-condições: Ator tem que estar autenticado no sistema(CdU03).  

### Fluxo principal

1. Ator clica na opção de mensalidades.  
2. Sistema exibe a aba mensalidades, dentro da aba mensalidades será exibida 3 opções[I01][A01][A02];  
3. Ator clica na opção mensalidade pagas;  
4. Sistema retorna a lista da mensalidades pagas em ordem cronológica;  
5. Ator clica em alguma mensalidade paga;  
6. Sistema retorna segunda via do boleto;  

### Fluxos alternativos
#### A01
1. Na etapa 2 ator clica no botão mensalidades vencidas;  
2. Sistema exibe os boletos vencidos em data cronológica;  
3. Ator clica em algum boleto;  
4. Sistema exibe uma tela com o boleto para ser pago;  

#### A02
1. Na etapa 2 ator clica no botão mensalidades a vencer;  
2. Sistema exibe os boletos a vencer em data cronológica;  
3. Ator clica em algum boleto;  
4. Sistema exibe uma tela com o boleto para ser pago;

## Interface
#### I01
1. Dentro da aba mensalidades será exibido 3 botões nessa respectiva ordem: Mensalidades pagas, mensalidade vencidas e mensalidades a vencer.  
<img width="416" height="465" alt="image" src="https://github.com/user-attachments/assets/7891436e-109b-4696-afa6-c6b19ac32732" />
## CdU05 ‐ Cadastrar eventos

Descrição: Este caso de uso descreve o processo de cadastro de eventos  
Ator principal: secretário

### Fluxo principal


1: Usuário acessa a página e seleciona a opção de cadastrar evento[A01][A02][I01]  
2: Sistema exibe campos para preenchimento [I02];  
3: Usuário preenche informações básicas e seleciona Data e Horário do evento;  
4: Sistema realiza a reserva do dia e horário, bloqueia para outros eventos e desbloqueia as outras áreas abaixo para inserção de dados. [E01]  
5: Usuário seleciona membros internos da instituição para participação, seleciona o espaço[I04] do evento, insere a descrição do evento e anexa documentos para o roteiro do evento. Usuário clica em salvar.  
6: Sistema envia e-mail para usuários listados, salva todas as informações e retorna mensagem indicando sucesso [E02].  

### Fluxo alternativo

##### A01

Ator – secretário

1: No passo 1 do fluxo original, Usuário seleciona a opção “Gerenciar eventos”  
2: Sistema retorna os eventos marcados  
3: Usuário seleciona um dos eventos  
4: Sistema retorna uma página semelhante a de cadastrar eventos, mas com as informações já preenchidas e permitindo a edição das informações [A02]  
5: Usuário clica em salvar informações.  
6: Sistema notifica a direção e os membros do corpo docente envolvido no evento acerca das alterações  

##### A02

1: No passo 2 do fluxo alternativo A01, usuário clica no botão "Excluir evento"  
2: Sistema retorna uma caixa de texto para o ator descrever os motivos do cancelamento do evento  
3: usuário descreve o motivo e confirma o cancelamento  
4: Sistema notifica usuários listados no evento, além de disponibilizar as datas para novos eventos

### Fluxo de exceção

##### E01

1: Caso o usuário recarregue a página ou ocorra algum erro de conexão durante o preenchimento, as informações da página são limpas a fim da manutenção do conceito de atomicidade.  

##### E02

1: No passo 6, caso ocorra algum erro ao salvar o usuário é informado e retorna ao passo 5.

### Interfaces

##### I01
<img width="487" height="482" alt="image" src="https://github.com/user-attachments/assets/206d64c4-c279-4915-8d18-aa702c9a4a63" /><br>
O cabeçalho da página deve ser fixo, tendo um banner da escola e uma faixa com as seguintes opções: Cadastrar evento, Eventos passados, Calendário, Gerenciar eventos, Filtro(…), parcerias; Centralizado à página, deve aparecer uma cadeia de cartões quadrados com um banner de eventos próximos e uma legenda sobreposta na parte inferior com uma pequena transparência, possuindo seu título, data e hora;

##### I02
<img width="707" height="431" alt="image" src="https://github.com/user-attachments/assets/48ab642c-3f37-4d25-bda3-70128de0009e" /><br>
Inclui calendário interativo(com limite do ano letivo vigente) que permite selecionar apenas dias livres.

##### I04

Lista de espaços disponíveis(Quadra, auditório, salas de aula, peça de teatro)
Descrição: Este caso de uso descreve o processo de cadastro de eventos

Ator principal: secretário

## Fluxo principal


1: Usuário acessa a página e seleciona a opção de cadastrar evento[A01][A02][I01]

2: Sistema realiza a reserva do dia [I02] e o bloqueia, além do horário, para outros eventos e desbloqueia as outras áreas abaixo para inserção de dados. [E01] 

3: Usuário determina o tipo de evento [I03] e membros internos da instituição para participarem da organização do evento.

4: Sistema prepara o envio de e-mails enunciativos aos membros convocados, mas sem realizar o envio.

5: Usuário realiza a alocação do espaço e materiais a serem utilizados [I04] no evento, além de uma área de solicitação de materiais necessários.

6: Sistema bloqueia os espaços alocados e materiais a serem utilizados para aquela data, além de preparar o envio de uma solicitação para adquirir outros materiais pendentes a tesouraria. 

7: Usuário insere a descrição do evento, além de anexar os documentos para o roteiro do evento.

8: Sistema prepara o envio do documento para a direção e aos membros convocados selecionados na lista.

9: Usuário confirma as informações e as salva.

10: Sistema realiza todas as operações de envio, reserva e guarda todas as informações após a confirmação do usuário, além de salvar todas as informações e arquivos em um banco de dados, com o objetivo de manutenção do conceito de atomicidade.

11: Banco de dados retorna acerca do sucesso ou falha do procedimento.


## Fluxo alternativo

##### A00

1: No passo 1 o usuário seleciona um evento;

2: O sistema vai para o passo 1 do [CdU04](https://github.com/knando/mesquita2025_2/wiki/CdU04))

##### A01

Ator – secretário

1: No passo 1 do fluxo original, Usuário seleciona a opção “Gerenciar eventos”

2: Sistema retorna uma página semelhante a de cadastrar eventos, mas com as informações já preenchidas e permitindo a edição das informações [A02]

3: Usuário clica em salvar informações.

4: Sistema notifica a direção e os membros do corpo docente envolvido no evento acerca das alterações


##### A02

1: No passo 2 do fluxo alternativo A01, usuário clica no botão "Excluir evento"

2: Sistema retorna uma caixa de texto para o ator descrever os motivos do cancelamento do evento

3: usuário descreve o motivo e confirma o cancelamento

4: Sistema notifica a direção e o corpo docente convocado para realização do evento, além de disponibilizar as datas da execução e equipamentos para novos eventos

## Fluxo de exceção

##### E01

1: Caso o usuário recarregue a página ou ocorra algum erro de conexão enquanto preenche as informações, as informações da página são limpas a fim da manutenção do conceito de atomicidade.

## Interfaces

##### I01

O cabeçalho da página deve ser fixo, tendo um banner da escola e uma faixa com as seguintes opções: Cadastrar evento, Eventos passados, Calendário, Gerenciar eventos, Filtro(…), parcerias; Centralizado à página, deve aparecer uma cadeia de cartões quadrados com um banner de eventos próximos e uma legenda sobreposta na parte inferior com uma pequena transparência, possuindo seu título, data e hora;

##### I02

Calendário interativo(com limite do ano letivo vigente) que permite selecionar apenas dias livres.

##### I03

Lista com opções: palestra, evento esportivo, colônia de férias, curso a parte, feira(…)

##### I04

lista de espaços disponíveis(Quadra, auditório, salas de aula, peça de teatro) e materiais, além de uma caixa de texto para solicitação de materiais adicionais.
## Caso de uso 04: Consultar eventos

Descrição: Este caso de uso descreve o acesso e consulta do usuário comum (não necessariamente logado) a informações referentes a eventos marcado e outros já realizado anteriormente


### Fluxo principal

Ator principal: anônimo

1: No passo 1([verificar CdU05](https://github.com/knando/mesquita2025_2/wiki/CdU05)), usuário clica em algum dos cartões de eventos já marcados[E01][I01]

2: Sistema abre uma página de tamanho reduzido do evento obscurecendo a página principal sobre a qual se posiciona, expandindo o banner promocional antes mostrado com o título. Ademais, abaixo do banner são mostradas informações mais detalhadas, contendo descrição, participantes, local e horário, e assunto. Por fim, no próximo ao rodapé da página, há duas opções, compartilhar e “Eventos semelhantes”[A01].

3: Usuário seleciona a opção compartilhar

4: Sistema retorna uma barra com o link do evento e um botão de “Copiar” ao lado, além de uma série de opções de aplicativos para compartilhamento com mensagem pré definida, como email, whatsapp(....)


### Fluxos alternativos

##### A01

1: No passo 2 do fluxo principal, Usuário seleciona a opção de “Eventos semelhantes”

2: Sistema redireciona a uma página com design semelhante de cartões à página inicial, mas mostrando apenas eventos de cunho semelhante ao do cartão original.


##### A02

1: No passo 1 do fluxo original([verificar CdU05](https://github.com/knando/mesquita2025_2/wiki/CdU05)), usuário seleciona a opção de “Eventos passados”

2: Sistema redireciona usuário para uma página semelhante a de “Eventos semelhantes” descrita no fluxo alternativo A02, mas demonstrando apenas cartões de eventos já realizados, além de possuir botões a direita que permitem filtrar a época em que os eventos foram realizados.

3: Usuário clica em algum dos cartões de algum evento já finalizado.

4: Sistema retorna uma página com informações acerca do evento(Local, participantes…) além de uma ata descrevendo o que foi realizado e os conteúdos abordados.


##### A03

1: No passo 1 do fluxo original, usuário seleciona a opção de “Calendário”

2: Sistema retorna uma lista resumida exibindo o título e data do evento separado por meses.

3: Usuário clica no título do evento.

4: Sistema redireciona usuário a página descrita no fluxo principal


### Fluxos de exceção

##### E01

1: Caso o usuário recarregue a página ou ocorra algum erro de conexão enquanto preenche as informações, as informações da página são limpas a fim da manutenção do conceito de atomicidade.


### Interfaces 

##### I01

Descrição visual da página: O cabeçalho da página deve ser fixo, tendo um banner da escola e uma faixa com as seguintes opções: Cadastrar evento, Eventos passados, Calendário, Gerenciar eventos, Filtro(…), parcerias; Centralizado à página, deve aparecer uma cadeia de cartões quadrados com um banner de eventos próximos e uma legenda sobreposta na parte inferior com uma pequena transparência, possuindo seu título, data e hora;

## Caso de uso 04: Consultar eventos

Descrição: Este caso de uso descreve o acesso e consulta do usuário comum (não necessariamente logado) a informações referentes a eventos marcados e outros já realizados anteriormente

Ator principal: Anônimo

### Fluxo principal

1: Ator acessa a página inicial do site;  
2: Sistema exibe cartões de evento [I01];  
3: Ator clica em algum dos cartões de evento [A02][A03]  
2: Sistema exibe informações do evento [I02].  
3: Usuário seleciona a opção compartilhar [A01];  
4: Sistema retorna opções para compartilhamento [I03].  

### Fluxos alternativos

##### A01

1: No passo 5 do fluxo principal, Usuário seleciona a opção de “Eventos semelhantes”  
2: Sistema exibe eventos de cunho semelhante ao do cartão original e retorna ao passo 3 [I01]  

##### A02

1: No passo 3 do fluxo principal o ator seleciona a opção de “Eventos passados”  
2: Sistema exibe apenas cartões de eventos já realizados e botões a direita que permitem filtrar a data em que os eventos foram realizados [I04]. Sistema retorna ao passo 3.  

##### A03

1: No passo 3 do fluxo principal, usuário seleciona a opção de “Calendário”  
2: Sistema retorna uma lista resumida exibindo o título e data do evento separado por meses.  
3: Usuário clica no título do evento.  
4: Sistema redireciona usuário a página descrita no fluxo principal  

### Interfaces 

##### I01
<img width="487" height="482" alt="image" src="https://github.com/user-attachments/assets/206d64c4-c279-4915-8d18-aa702c9a4a63" /><br>
O cabeçalho da página deve ser fixo, tendo um banner da escola e uma faixa com as seguintes opções: Cadastrar evento, Eventos passados, Calendário, Gerenciar eventos, Filtro(…), Parcerias;  
Centralizado à página, deve aparecer uma cadeia de cartões quadrados com um banner de eventos próximos e uma legenda sobreposta na parte inferior com uma pequena transparência, possuindo seu título, data e hora;  

##### I02
<img width="489" height="433" alt="image" src="https://github.com/user-attachments/assets/34e1d9f6-6414-4986-a934-44cafa2c6f6c" /><br>
Sistema abre uma página de tamanho reduzido do evento obscurecendo a página principal sobre a qual se posiciona, expandindo o banner promocional antes mostrado com o título. Ademais, abaixo do banner são mostradas informações mais detalhadas, contendo descrição, participantes, local e horário, e assunto. Por fim, próximo ao rodapé da página, há duas opções, compartilhar e “Eventos semelhantes”

##### I03
<img width="484" height="423" alt="image" src="https://github.com/user-attachments/assets/e97acfa7-51d1-4a90-89cb-6321ee1dfba3" /><br>
Barra com o link do evento e um botão de “Copiar” ao lado, além de uma série de opções de aplicativos para compartilhamento com mensagem pré definida ou por e-mail
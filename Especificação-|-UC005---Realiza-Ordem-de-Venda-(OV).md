**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC005 |
| Atores | Principal: Market|
| Sumário | O sistema recebe a ordem de venda do Market e a realiza |
| Complexidade | Média |
| Pré-Condições | O Market deve enviar a ordem de venda solicitada pelo Investidor para que o sistema possa realizar |
| Pós-Condições | O sistema deve informar ao Market que a ordem de venda foi realizada ou não |
| Ponto de Inclusão | UC007 |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O Market recebe uma ordem de venda de um investidor e envia para o sistema.
2. O sistema armazena a ordem de venda e valida o usuário.
3. O sistema verifica que não existe contas desse usuário em outros Markets.
4. O sistema verifica se existe ordem de compra compatível com a ordem de venda.
5. O sistema informa ao Market que a ordem de venda foi realizada com sucesso.
</pre>

**Fluxo Alternativo**
<pre>
3. O usuário tem conta em outro Market.
3b1. O sistema verifica que o usuário solicitante possui conta em outro market.
3b2. O sistema descarta a ordem de venda.
3b3. Retorna para o passo 1 do fluxo principal.

4b. Não existe ordem de compra para a ordem de venda 
4b1. O sistema verifica que não há ordem de compra para a ordem de venda no momento.
4b2. Retorna para o passo 2 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
1b. Sistema Não Recebe a Ordem de Venda 
1b1. O sistema informa ao Market que não foi possível receber a ordem de venda.
1b2. Retorna ao passo 1 do fluxo principal.
</pre>

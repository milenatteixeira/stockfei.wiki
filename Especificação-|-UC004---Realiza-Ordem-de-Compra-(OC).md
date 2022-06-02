**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC004 |
| Atores | Principal: Market|
| Sumário | O sistema recebe a ordem de compra do Market e a realiza |
| Complexidade | Média |
| Pré-Condições | O Market deve enviar a ordem de compra solicitada pelo Investidor para que o sistema possa realizar |
| Pós-Condições | O sistema deve informar ao Market que a ordem de compra foi realizada ou não |
| Ponto de Inclusão | UC007 |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O Market recebe uma ordem de compra de um investidor e envia para o sistema.
2. O sistema armazena a ordem de compra e valida o usuário com o UC005.
3. O UC005 verifica que não existe contas desse usuário em outros Markets.
4. O sistema valida a ordem de compra com o UC007.
5. O UC007 verifique que existe uma ordem de venda que combina com a ordem de compra solicitada.
4. O sistema informa ao Market que a ordem de compra foi realizada com sucesso.
</pre>

**Fluxo Alternativo**
<pre>
3. O usuário tem conta em outro Market.
3b1. O UC005 verifica que o usuário solicitante possui conta em outro market.
3b2. O sistema descarta a ordem de compra.
3b3. Retorna para o passo 1 do fluxo principal.

5b. Não existe ordem de venda para a ordem de compra
5b1. O UC007 verifica que não há ordem de venda para a ordem de compra no momento.
5b2. Retorna para o passo 2 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
1b. Sistema Não Recebe a Ordem de Compra
1b1. O sistema informa ao Market que não foi possível receber a ordem de compra.
1b2. Retorna ao passo 1 do fluxo principal.

3b. UC005 não encontrado
3b1. O sistema não consegue passar para o UC005 validar.
3b2. Retorna ao passo 2 do fluxo principal.

4b. UC007 não encontrado
4b1. O sistema não consegue passar para o UC007 validar.
4b2. Retorna ao passo 4 do fluxo principal.
</pre>

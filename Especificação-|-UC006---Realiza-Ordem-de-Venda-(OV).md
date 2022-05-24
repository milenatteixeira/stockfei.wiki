**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC006 |
| Atores | Principal: Market|
| Sumário | O sistema recebe a ordem de venda do Market e a realiza |
| Complexidade | Média |
| Pré-Condições | O Market deve enviar a ordem de venda solicitada pelo Investidor para que o sistema possa realizar |
| Pós-Condições | O sistema deve informar ao Market que a ordem de venda foi realizada ou não |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O Market recebe uma ordem de venda de um investidor e envia para o sistema.
2. O sistema recebe a ordem de venda e a valida com o UC007.
3. O UC007 verifica que existe uma ordem de compra que combina com a ordem de venda solicitada.
4. O sistema informa ao Market que a ordem de venda foi realizada com sucesso.
</pre>

**Fluxo Alternativo**
<pre>
3b. Não existe ordem de compra para a ordem de venda 
3b1. O UC007 verifica que não há ordem de compra para a ordem de venda no momento.
3b2. Retorna para o passo 2 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
1b. Sistema Não Recebe a Ordem de Venda 
1b1. O sistema informa ao Market que não foi possível receber a ordem de venda .
1b2. Retorna ao passo 1 do fluxo principal.

2b. UC007 não encontrado
2b1. O sistema não consegue passar para o UC007 validar.
2b2. Retorna ao passo 2 do fluxo principal.
</pre>

**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC007 |
| Atores | Principal: Market|
| Sumário | O sistema valida se existe match entre ordens de compra e ordens de venda |
| Complexidade | Média |
| Pré-Condições | O sistema deve verificar se existe relação entre as ordens de compra e ordens de venda disponíveis |
| Pós-Condições | O sistema deve informar ao UC004 e UC006 que existe relação |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O sistema recebe uma OC ou OV dos UC004 e UC006.
2. O sistema verifica se o valor da ação solicitada no UC004 é igual ao valor da ação solicitada no UC006.
3. O sistema informa ao UC004 e ao UC006 que o valor é igual e pode ser realizada a negociação.
</pre>

**Fluxo Alternativo**
<pre>
1b. Não é recebido nenhuma OC ou OV
1b1. O sistema não recebe solicitação de verificação entre OC e OV.
1b2. Retorna para o passo 1 do fluxo principal.

2b. Valores de OC e OV diferem
2b1. O sistema valida que os valores das OC e OV não são iguais.
2b2. Retorna ao passo 1 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
2b. Sistema Não Verifica Valores
2b1. O sistema não consegue verificar os valores das OC e OV.
2b2. Retorna ao passo 2 do fluxo principal.
</pre>

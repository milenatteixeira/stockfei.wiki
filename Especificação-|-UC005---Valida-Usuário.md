**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC005 |
| Atores | Principal: Market|
| Sumário | O sistema verifica se o usuário tem cadastro em outro Market |
| Complexidade | Média |
| Pré-Condições | O Market deve enviar uma OC ou OV de um usuário |
| Pós-Condições | O sistema deve informar ao Market se o usuário tem outras contas em outros Markets |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O sistema recebe uma OC ou OV de um Market.
2. O sistema verifica se o usuário dessa OC ou OV tem conta em outro Market.
3. O sistema valida que o usuário não existe em outros Markets.
4. O sistema procede com as realiações de OC ou OV.
</pre>

**Fluxo Alternativo**
<pre>
3b. O usuário tem conta em outros Markets
3b1. O sistema valida que o usuário tem conta em um Market alternativo.
3b2. O sistema não realiza a OC ou OV e informa ao Market o motivo.
3b3. Retorna ao passo 1 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
1b. Sistema Não Recebe uma OC ou OV
1b1. O sistema informa ao Market que não foi possível receber a OC ou OV.
1b2. Retorna ao passo 1 do fluxo principal.

2b. Não é possível verificar
2b1. O sistema não consegue verificar se o usuário existe em outros Markets.
2b2. Retorna ao passo 2 do fluxo principal.
</pre>

**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC008 |
| Atores | Principal: Market|
| Sumário | O sistema fecha o pregão e fica indisponível para receber ordens de compra e venda |
| Complexidade | Média |
| Pré-Condições | O sistema deve fechar o pregão |
| Pós-Condições | O sistema deve ficar indisponível parar receber ordens de compra e venda do Market |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O sistema valida se o horário atual é 16:00 PM.
2. O sistema informa ao Market que está indisponível para receber ordens de compra e venda de ações.
3. O sistema fica em stand-by.
</pre>

**Fluxo Alternativo**
<pre>
1b. O horário atual é antes de 4:00 PM.
1b1. O sistema não fecha o pregão pois está dentro do horário comercial.
1b2. Retorna ao passo 1 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
1b. Sistema Não Consegue Validar a Hora
1b1. O sistema não valida a hora atual para fechar o pregão.
1b2. Retorna ao passo 1 do fluxo principal.

2b. Market inacessível
2b1. O sistema não consegue se conectar ao Market para informar que o pregão está fechado.
2b2. Retorna ao passo 2 do fluxo principal.

3b. O sistema recebe OC e OV
3b1. O sistema recebe OC e OV mesmo que o pregão esteja fechado.
3b2. O sistema informa ao Market que não é possível realizar OC e OV.
3b3. Retorna ao passo 3 do fluxo principal.
</pre>

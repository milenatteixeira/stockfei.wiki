**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC003 |
| Atores | Principal: Market|
| Sumário | O sistema abre o pregão e fica disponível para receber ordens de compra e venda |
| Complexidade | Média |
| Pré-Condições | O sistema deve abrir o pregão |
| Pós-Condições | O sistema deve ficar disponível parar receber ordens de compra e venda do Market |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O sistema valida se o horário atual é 10:00 AM.
2. O sistema informa ao Market que está disponível para receber ordens de compra e venda de ações.
3. O sistema fica a espera de solicitações do Market.
</pre>

**Fluxo Alternativo**
<pre>
1b. O horário atual é antes de 10:00 AM.
1b1. O sistema não abre o pregão pois está fora do horário comercial.
1b2. Retorna ao passo 1 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
1b. Sistema Não Consegue Validar a Hora
1b1. O sistema não valida a hora atual para abrir o pregão.
1b2. Retorna ao passo 1 do fluxo principal.

2b. Market inacessível
2b1. O sistema não consegue se conectar ao Market para informar que o pregão está aberto.
2b2. Retorna ao passo 2 do fluxo principal.
</pre>

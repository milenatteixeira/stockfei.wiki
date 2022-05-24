Feito por: [Marcella Costa](https://github.com/MarceCM) <br>

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC005 |
| Atores | Principal: Investidor|
| Sumário | Solicitar Venda de Ação ao Dealbroker.|
| Complexidade | Alta |
| Pré-Condições | O sistema deve exibir página de venda para que o Investidor possa fazer negociação.|
| Pós-Condições | O sistema deve confirmar que a venda foi realizada. |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O Investidor entra no sistema;
2. O sistema exibe a página para que o investidor consiga realizar a solicitação de venda;
3. O Investidor preenche o formulário com os dados para negociação;
4. O sistema salva essas informações;
5. Sistema envia solicitação ao Dealbroker;
6. Sistema avisa ao Investidor que a ação dele foi vendida.
7. Sistema repassa o valor para o investidor e atualiza o saldo.
</pre>

**Fluxo Alternativo**
<pre>
4b. Sistema não salva as informações por falta de informações e/ou informações erradas;
4b1. Retorna ao passo 3 do fluxo principal.

6b. Sistema avisa ao comprador que a ação dele não foi vendida por falta de match;
6b1. Retorna ao passo 2 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
2b. Sistema não exibe a página para preenchimento do investidor;
2b1. Retorna ao passo 1 do fluxo principal.

5b. Sistema não consegue enviar solicitação ao Dealbroker;
5b1. Retorna ao passo 2 do fluxo principa.
</pre>


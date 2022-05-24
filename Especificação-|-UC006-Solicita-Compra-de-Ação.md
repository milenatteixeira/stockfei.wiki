Feito por: [Marcella Costa](https://github.com/MarceCM) <br>

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC006|
| Atores | Principal: Investidor|
| Sumário | Solicitar Compra de Ação ao Dealbroker.|
| Complexidade | Alta |
| Pré-Condições | O sistema deve exibir catálogo de ações para que o Investidor possa escolher qual a melhor ação para ele.|
| Pós-Condições | O sistema deve confirmar que a compra foi realizada. |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O Investidor entra no sistema;
2. O sistema exibe o catálogo de ações para que o investidor escolha a melhor opção para ele;
3. O Investidor seleciona a ação que ele quer comprar;
4. O sistema salva essas informações;
5. Sistema envia solicitação ao Dealbroker;
6. Sistema avisa ao investidor que a compra foi realizada com sucesso;
7. Sistema debita o valor da compra e atualiza o saldo.
</pre>

**Fluxo Alternativo**
<pre>
6b. Sistema avisa ao investidor que a compra não foi realizada por falta de saldo;
6b1. Retorna ao passo 2 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
2b. Sistema não exibe o catálogo para escolha do cliente;
2b1. Retorna ao passo 1 do fluxo principal.

5b. Sistema não consegue enviar solicitação ao Dealbroker;
5b1. Retorna ao passo 2 do fluxo principa.
</pre>


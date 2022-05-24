Feito por: [Marcella Costa](https://github.com/MarceCM) <br> <br>

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC003 |
| Atores | Principal: Investidor|
| Sumário | Realizar depósito de dinheiro na conta corrente da corretora.|
| Complexidade | Baixa |
| Pré-Condições | O sistema deve exibir os dados para que o Investidor possa realizar o depósito.|
| Pós-Condições | O sistema deve confirmar que recebeu o dinheiro, exibir o valor que foi depositado e atualizar o saldo da conta.|
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O Investidor entra no sistema;
2. O sistema exibe a página com os dados da conta corrente para que o Investidor possa realizar o depósito;
3. O Investidor realiza o depósito usando as informações da conta corrente da corretora;
4. O sistema valida o recebimento do dinheiro;
5. Sistema mostra uma mensagem de sucesso no recebimento do dinheiro;
6. Sistema mostra qual o valor depositado e atualiza o saldo da conta.
</pre>

**Fluxo Alternativo**
<pre>
4b. Sistema valida que não recebeu o dinheiro;
4b1. Sistema mostra uma mensagem de erro; 
4b2. Retorna ao passo 2 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
2b. Sistema não exibe a página com os dados da conta corrente;
2b1. Retorna ao passo 1 do fluxo principal.
</pre>

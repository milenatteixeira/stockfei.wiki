Feito por: [Marcella Costa](https://github.com/MarceCM) <br>

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC004 |
| Atores | Principal: Investidor|
| Sumário | Sacar dinheiro da conta corrente da corretora.|
| Complexidade | Baixa |
| Pré-Condições | O sistema deve exibir página para que o Investidor consiga sacar o dinheiro.|
| Pós-Condições | O sistema deve confirmar que o dinheiro saiu da conta e atualizar o saldo da conta. |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O Investidor entra no sistema;
2. O sistema exibe a página para que o cliente consiga realizar o saque da conta;
3. O Investidor realiza o o saque preenchendo as informações do banco de destino;
4. O sistema valida o saque do dinheiro;
5. Sistema mostra uma mensagem de sucesso no saque do dinheiro;
6. Sistema mostra qual o valor sacado e atualiza o saldo da conta.
</pre>

**Fluxo Alternativo**
<pre>
4b. Sistema valida que o dinheiro não foi sacado;
4b1. Sistema mostra uma mensagem de erro; 
4b2. Retorna ao passo 2 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
2b. Sistema não exibe a página de saque;
2b1. Retorna ao passo 1 do fluxo principal.
</pre>


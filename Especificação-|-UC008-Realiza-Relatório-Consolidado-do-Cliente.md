Feito por: [Marcella Costa](https://github.com/MarceCM) <br>

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC008|
| Atores | Principal: Administração |
| Sumário | Realizar relatório consolidado. |
| Complexidade | Média |
| Pré-Condições | Sistema passar todas as informações do investidor para a administração. |
| Pós-Condições | A administração envia o relatório do investidor para o Dealbroker. |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. Administração solicita informações para o sistema sobre o investidor;
2. Sistema repassa as informações para a administração;
3. Administração realiza o relatório consolidado contendo com todos os ativos em posse dos seus clientes no
encerramento do pregão.;
4. Administração repassa esse relatório para o Dealbroker;
</pre>

**Fluxo Alternativo**
<pre>
3b. Administração não consegue montar o relatório por falta de informações;
3b1. Retorna ao passo 1 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
2b. Sistema não consegue repassar as informação do investidor para a administração;
2b1. Retorna ao passo 1 do fluxo principal.
</pre>


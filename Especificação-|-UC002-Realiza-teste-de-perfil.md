Feito por: [Marcella Costa](https://github.com/MarceCM) <br>

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC002 |
| Atores | Principal: Investidor|
| Sumário | Realizar teste para saber se o investidor é compatível com o Dealbroker.|
| Complexidade | Média |
| Pré-Condições | O sistema deve exibir o formulário de teste para o investidor preencher.|
| Pós-Condições | O sistema deve armazenar as informações do teste e validar se o investidor é compatível.|
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. Sistema mostra o formulário de teste para o Investidor;
2. Investidor preenche o formulário com todas as suas características quando se trata sobre o seu dinheiro;
3. Sistema armazena as respostas;
4. Sistema valida que Investidor é compatível;
5. Sistema retorna a página de cadastro para completar o cadastro do Investidor na corretora.  
</pre>

**Fluxo Alternativo**
<pre>
4b. Sistema valida que o investidor não é compatível com o Dealbroker;
4b1. Sistema notifica que ao investidor que não pode concluir o cadastro. 
</pre>

**Fluxo de Exceção**
<pre>
4c. Sistema não consegue chegar em uma conclusão e da erro;
4c1. Retorna ao passo 2 do fluxo principal.
</pre>

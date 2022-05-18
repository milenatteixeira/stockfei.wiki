**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC001 |
| Atores | Principal: Empresa|
| Sumário | Realiza a entrega das ações ao sistema |
| Complexidade | Média |
| Pré-Condições | O sistema deve disponibilizar uma plataforma para a empresa disponibilizar suas ações e o valor delas |
| Pós-Condições | O sistema deve armazenar as informações das ações e disponibiliza-las para o Market posteriormente |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. A empresa abre o capital e divide o valor em uma quantidade de ações.
2. A empresa disponibiliza a quantidade de ações e o valor delas para o sistema.
3. O sistema armazena as ações e solicita um código para a ação da empresa.
4. A empresa disponibiliza o código.
5. O sistema valida se o código contém quatro letras e um dígito.
6. O sistema armazena as informações da ação e notifica a empresa.
</pre>

**Fluxo Alternativo**
<pre>
5b. A empresa não disponibiliza um código válido.
5b1. O sistema informa quais são os erros no código e solicita uma nova tentativa.
5b2. Retorna ao passo 4 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
3b. Sistema Não Armazena
3b1. O sistema não armazena as informações.
3b2. Retorna ao passo 2 do fluxo principal.
</pre>

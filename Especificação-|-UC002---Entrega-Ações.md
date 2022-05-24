**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC002 |
| Atores | Principal: Market |
| Sumário | O sistema realiza a entrega das ações ao Market |
| Complexidade | Baixa |
| Pré-Condições | O sistema deve disponibilizar as ações disponíveis para o Market |
| Pós-Condições | O Market deve armazenar as informações das ações e disponibiliza-las nos pregões |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O Market solicita uma atualização das ações disponíveis para o sistema.
2. O sistema disponibiliza as ações para o Market.
3. O Market armazena as ações disponíveis.
</pre>

**Fluxo de Exceção**
<pre>
3b. Sistema não tem novas ações para serem disponibilizadas
3b1. Retorna ao passo 2 do fluxo principal.
</pre>

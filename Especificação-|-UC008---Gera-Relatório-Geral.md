**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC008 |
| Atores | Principal: Administrador|
| Sumário | O administrador solicita um relatório geral uma quantidade de pregões para o sistema |
| Complexidade | Média |
| Pré-Condições | O administrador deve solicitar um relatório geral para o sistema |
| Pós-Condições | O sistema deve gerar o relatório e disponibilizar para o admistrador |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O administrador irá solicitar um relatório de uma quantidade N para o sistema.
2. O sistema verifica se a quantidade é igual ou maior que 10.
3. O sistema gera o relatório geral dos últimos N pregões para o administrador.
4. O sistema disponibiliza o relatório para o administrador.
</pre>

**Fluxo Alternativo**
<pre>
2b. A quantidade é menor que 10
2b1. O sistema não gera o relatório geral pois é necessário ter 10 ou mais pregões solicitados.
2b2. Retorna para o passo 2 do fluxo principal.

3b. Não existe a quantidade solicitada
3b1. O sistema não gera o relatório geral pois não existe a quantidade de pregões solicitados.
3b2. Retorna para o passo 1 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
3b. Não é possível gerar o relatório
1b1. O sistema informa ao administrador que não é possível gerar o relatório.
1b2. Retorna ao passo 3 do fluxo principal.
</pre>

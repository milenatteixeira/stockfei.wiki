**Feito por [Milena Teixeira](https://github.com/milenatteixeira)**

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC009 |
| Atores | Principal: Administrador|
| Sumário | O administrador solicita um relatório consolidado do último pregão para o sistema |
| Complexidade | Média |
| Pré-Condições | O administrador deve solicitar um relatório consolidado para o sistema |
| Pós-Condições | O sistema deve gerar o relatório e disponibilizar para o admistrador |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O administrador irá solicitar um relatório do último pregão para o sistema.
2. O sistema verifica se o pregão foi finalizado.
3. O sistema gera o relatório consolidado de todas as negociações que ocorreram no pregão.
4. O sistema disponibiliza o relatório para o administrador.
</pre>

**Fluxo Alternativo**
<pre>
2b. O pregão não foi finalizado
2b1. O sistema não gera o relatório consolidado pois o pregão ainda está em andamento.
2b2. Retorna para o passo 2 do fluxo principal.
</pre>

**Fluxo de Exceção**
<pre>
3b. Não é possível gerar o relatório
1b1. O sistema informa ao administrador que não é possível gerar o relatório.
1b2. Retorna ao passo 3 do fluxo principal.

2b. UC007 não encontrado
2b1. O sistema não consegue passar para o UC007 validar.
2b2. Retorna ao passo 2 do fluxo principal.
</pre>

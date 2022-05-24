Made by: Marcella Costa <br>

|  | Caso de Uso |
| ------ | ------ |
| Identificador | UC001 |
| Atores | Principal: Cliente|
| Sumário | Realizar cadastro na corretora |
| Complexidade | Baixa |
| Pré-Condições | O sistema deve exibir o campo de cadastro para o cliente preencher com os dados |
| Pós-Condições | O sistema deve armazenar as informações do cadastro do cliente |
| Ponto de Inclusão | UC002 - Realizar teste de perfil|
| Ponto de Extensão | Não há |

--------------------------


**Fluxo Principal**
<pre>
1. O cliente entra no sistema;
2. O sistema exibe o formulário de cadastro;
3. O cliente preenche o formulário com as informações necessárias;
4. O sistema armazena essas informações;
5. Sistema chama caso de uso UC002 para validar cadastro;
6. Caso de uso retorna que o cliente é compatível;
7. O sistema notifica o cliente que a conta foi criada com sucesso.
</pre>

**Fluxo Alternativo**
<pre>
6b. Caso de uso retorna que o cliente é incompatível;
6b1. Sistema notifica que a conta não pode ser criada. 
</pre>

**Fluxo de Exceção**
<pre>
4b. Sistema não consegue armazenar informações;
4b1. Retorna ao passo 3 do fluxo principal.

5b. Sistema não consegue chamar o caso de uso;
5b1. Retorna ao passo 5 do fluxo principal.
</pre>

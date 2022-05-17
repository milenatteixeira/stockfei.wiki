## Diagrama de Casos de Uso
![](https://raw.githubusercontent.com/milenatteixeira/stockfei/main/dealbroker/casos-de-uso/diagram-usecases.jpg)

<details>
  <summary>Dicionário de Dados:</summary>
  
  ### Atores do sistema:
  * Market:

  ### Casos de uso:
  * UC001 - Disponibiliza Ações: funcionalidade na qual o sistema irá disponibilizar as ações disponíveis para o Market.
  * UC002 - Realiza Abertura do Pregão: funcionalidade na qual efetivamente estará sendo executado o serviço contratado.
  * UC003 - Realiza Ordem de Compra (OC): funcionalidade na qual o cliente irá fazer o pagamento do serviço contratado.
  * UC004 - Realiza Ordem de Venda (OV): funcionalidade na qual o cliente deverá executar ao finalizar o serviço e o pagamento, avaliando o serviço com o objetivo de criar um histórico.
  * UC005 - Realiza Fechamento do Pregão: funcionalidade que será utilizada pelo caso de uso que realiza o pagamento, para que seja externalizada a responsabilidade do gerenciamento dos meios de pagamento que o usuário poderá escolher.
  * UC006 - Gera Relatório Consolidado: funcionalidade que servirá para que o usuário possa se autenticar ao sistema utilizando credenciais como nome de usuário e senha, para que possa utilizar o sistema.
  * UC007 - Gera Relatório Geral: funcionalidade na qual o usuário autorizará o prestador a iniciar e encerrar a realização dos serviços.
  * UC008 - Valida Usuário: funcionalidade opcional na qual o usuário poderá optar ao não concordar com a execução do serviço solicitado.
</details>
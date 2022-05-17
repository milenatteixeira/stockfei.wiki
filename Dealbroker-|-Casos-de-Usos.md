## Diagrama de Casos de Uso
![](https://raw.githubusercontent.com/milenatteixeira/stockfei/main/dealbroker/casos-de-uso/diagram-usecases.jpg)

<details>
  <summary>Dicionário de Dados:</summary>
  
  ### Atores do sistema:
  * Market:
  * Empresa:

  ### Casos de uso:
  * UC001 - Entrega Ações: funcionalidade na qual o sistema irá receber as ações disponíveis de uma empresa.
  * UC002 - Disponibiliza Ações: funcionalidade na qual o sistema irá disponibilizar as ações disponíveis para o market.
  * UC003 - Realiza Abertura do Pregão: funcionalidade na qual o sistema abrirá um pregão para que o market possa autorizar que os acionistas possam fazer suas negociações.
  * UC004 - Realiza Ordem de Compra (OC): funcionalidade na qual o sistema irá realizar a ordem de compra recebida do market.
  * UC005 - Valida Usuário: funcionalidade na qual o sistema irá validar se o usuário que solicitou a ordem tem conta em algum outro market.
  * UC006 - Realiza Ordem de Venda (OV): funcionalidade na qual o sistema irá realizar a ordem de venda recebida do market.
  * UC007 - Realiza Fechamento do Pregão: funcionalidade na qual o sistema fechará o período do pregão vigente, fazendo com que não ocorram mais negociações.
  * UC008 - Gera Relatório Consolidado: funcionalidade que o sistema extrairá todos as informações referentes a um pregão.
  * UC009 - Gera Relatório Geral: funcionalidade que o sistema extrairá todos as informações referentes a 10 ou mais pregões.
</details>
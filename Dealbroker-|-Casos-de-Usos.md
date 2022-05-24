## Diagrama de Casos de Uso
![](https://raw.githubusercontent.com/milenatteixeira/stockfei/main/dealbroker/casos-de-uso/diagram-usecases2.jpg)

<details>
  <summary>Dicionário de Dados:</summary>
  
  ### Atores do sistema:
  * Market: sistema no qual as negociações de fato acontecem, seja de empresa para acionista ou de acionista a acionista, de acordo com as necessidades.
  * Empresa: se refere a empresa que abrirá seu capital e disponibilizará uma quantidade de ações a um valor para que sejam compradas.

  ### Casos de uso:
  * UC001 - Disponibiliza Ações: funcionalidade na qual a empresa irá disponibilizar as ações para o dealbroker.
  * UC002 - Entrega Ações: funcionalidade na qual o sistema irá disponibilizar as ações disponíveis para o market.
  * UC003 - Realiza Abertura do Pregão: funcionalidade na qual o sistema abrirá um pregão para que o market possa autorizar que os acionistas possam fazer suas negociações.
  * UC004 - Realiza Ordem de Compra (OC): funcionalidade na qual o sistema irá realizar a ordem de compra recebida do market.
  * UC005 - Valida Usuário: funcionalidade na qual o sistema irá validar se o usuário que solicitou a ordem tem conta em algum outro market.
  * UC006 - Realiza Ordem de Venda (OV): funcionalidade na qual o sistema irá realizar a ordem de venda recebida do market.
  * UC007 - Compara OC com OV: funcionalidade na qual o sistema irá realizar combinações entre ordens de compra e ordens de venda compatíveis.
  * UC008 - Realiza Fechamento do Pregão: funcionalidade na qual o sistema fechará o período do pregão vigente, fazendo com que não ocorram mais negociações.
  * UC009 - Gera Relatório Consolidado: funcionalidade que o sistema extrairá todos as informações referentes a um pregão.
  * UC0010 - Gera Relatório Geral: funcionalidade que o sistema extrairá todos as informações referentes a 10 ou mais pregões.
</details>
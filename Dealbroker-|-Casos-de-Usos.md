## Diagrama de Casos de Uso
![](https://raw.githubusercontent.com/milenatteixeira/stockfei/main/dealbroker/casos-de-uso/diagram-usecases.jpg)

<details>
  <summary>Dicionário de Dados:</summary>
  
  ### Atores do sistema:
  * Cliente: usuários finais que irão utilizar o sistema para agendamento de serviços gerais.
  * Prestador: usuários intermediários que utilizarão o sistema para disponibilizar seus serviços de mão de obra.
  * Gateway de Pagamento: sistema ou serviço externo que irá gerenciar os meios de pagamento.

  ### Casos de uso:
  * UC001 - Realiza Agendamento: funcionalidade na qual o cliente irá solicitar o agendamento do serviço escolhido.
  * UC002 - Realiza Serviço: funcionalidade na qual efetivamente estará sendo executado o serviço contratado.
  * UC003 - Realiza Pagamento: funcionalidade na qual o cliente irá fazer o pagamento do serviço contratado.
  * UC004 - Avalia Prestador: funcionalidade na qual o cliente deverá executar ao finalizar o serviço e o pagamento, avaliando o serviço com o objetivo de criar um histórico.
  * UC005 - Gerencia Pagamento: funcionalidade que será utilizada pelo caso de uso que realiza o pagamento, para que seja externalizada a responsabilidade do gerenciamento dos meios de pagamento que o usuário poderá escolher.
  * UC006 - Autentica o Usuário: funcionalidade que servirá para que o usuário possa se autenticar ao sistema utilizando credenciais como nome de usuário e senha, para que possa utilizar o sistema.
  * UC007 - Autoriza o Prestador: funcionalidade na qual o usuário autorizará o prestador a iniciar e encerrar a realização dos serviços.
  * UC008 - Realiza Ressarcimento: funcionalidade opcional na qual o usuário poderá optar ao não concordar com a execução do serviço solicitado.
  * UC009 - Realiza Cadastro: funcionalidade na qual o usuário realizará o seu cadastro na plataforma.
</details>
Durante o fluxo de pagamento o módulo pode criar e/ou alterar transações associadas às faturas, essas transações **não devem ser excluídas ou editadas manualmente** ou isso pode causar erros nas confirmações de pagamento e na criação de 2ª via do boleto.
1. Transações com status diferente de _paid_ sempre tem o valor R$0,00. São criadas para evitar boletos duplicados e não devem ser apagadas ou editadas manualmente.

2. Transações criadas pelo módulo Gofas Boleto Simples para WHMCS sempre iniciam com a sigla _gbsp_ e possuem o seguinte formato:
![](https://s3.amazonaws.com/uploads.gofas.me/wp-content/uploads/2020/12/07164931/WHMCS_-_Fatura_No_28.png)
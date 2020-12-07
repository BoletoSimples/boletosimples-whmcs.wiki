Siga os passos a seguir para diagnosticar erros do módulo cuja mensagem retornada nas telas do WHMCS não seja suficiente para solucionar sua dificuldade.
1. Ative a opção "_5- Salvar Logs_" nas configurações do módulo;
2. No painel administrativo do seu WHMCS, acesse _Utilitários > Logs > Log de Módulo_ e clique em "Ativar Log de Debug";
3. Reproduza o erro e recarregue a página _Log de Módulo_;
4. Para obtenção de suporte, copie todo o texto nos campos _Requisição_ e _Resposta_, cole em um [gist](https://gist.github.com/) e abra um [issue](https://github.com/BoletoSimples/boletosimples-whmcs/issues). Crie arquivos separados no mesmo _gist_ para request e _response_.

Os logs referentes ao módulo Gofas Boleto Simples para WHMCS possuem o seguinte formato:
![](https://s3.amazonaws.com/uploads.gofas.me/wp-content/uploads/2020/12/07170820/WHMCS_-_Log_de_Debug_dos_Mo%CC%81dulos_do_Sistema.png)
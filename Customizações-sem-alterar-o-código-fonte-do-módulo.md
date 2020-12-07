1. Crie uma pasta com o nome `params` dentro do diretório `includes` do módulo. O caminho da pasta `params` relativo à raiz da instalação do WHMCS deve ser este: `/modules/gateways/boletosimples/includes/params/`;
2. Para alterar qualquer variável definida pelo módulo, copie o arquivo params.php para o diretório `/modules/gateways/boletosimples/includes/params/`;
3. Defina os novos valores das variáveis que você deseja alterar e apague todo o restante do código que não deve ser modificado;

Exemplo. Alterando o texto exibido na fatura que descreve taxa/desconto aplicada:
`
<?php
/**
 * Módulo Gofas Boleto Simples para WHMCS
 * docs        https://gofas.net/?p=13549
 * copyright          2020 Gofas Software
 * version                          1.0.0
 * license                            MIT
 */

// Alterando o texto exibido na fatura que descreve taxa/desconto aplicada:
// $discount_tax_message			= '<p>Tarifa do Boleto: ('.$discount_tax_value.'%) R$'.number_format( $discount_tax_valueRS,  2, ',', '.' ).'</p>'; // Original
// Novo
$discount_tax_message = '<p>Desconto recusado: ('.$discount_tax_value.'%) R$'.number_format( $discount_tax_valueRS,  2, ',', '.' ).'</p>';

`
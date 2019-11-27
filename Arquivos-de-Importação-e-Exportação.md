## **Importação**

Os arquivos de importação devem estar localizados no diretório configurado em "**ImportDirectoryInput**".
A nomenclatura deve conter, no final do arquivo, a data do dia no padrao "yyyyMMdd".

Após a importação os arquivos da pasta "**ImportDirectoryInput**" são jogados para um diretório chamado "**Processed**".

Após o processamento, o sistema joga os arquivos de retorno para a pasta "**ImportDirectoryOutput**". 

Nesse diretório são gerados dois arquivos:
* Um arquivo de saída, com os dados solicitados: Quantidade de clientes no arquivo de entrada, quantidade de vendedores no arquivo de entrada, ID da venda mais cara.
* Um arquivo de saída com as informações dos erros encontrados usando algumas validações básicas. Esse arquivo possui a extenção ".RET"

Arquivo de saída .RET:
-------
001ç38398456870çPedroç50000 => 
001ç3245678865çPauloç40000.99 => Salesman.CPF-Documento invalido
002ç30998458123485çJose da SilvaçRural => 
002ç390987674567çEduardo PereiraçRural => Client.CNPJ-Documento invalido
003ç10ç[1-10-100,2-30-2.50,3-40-3.10]çPedro => 
003ç08ç[1-34-10,2-33-1.50,3-40-0.10]çPaulo => 
-------











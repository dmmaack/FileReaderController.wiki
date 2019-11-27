O aplicativo roda em uma janela do Command do Windows. Abra uma janela do command, acesse o diretório onde está a compilção da aplicação e digite "**FileReaderController.App**" e pressione [enter].

### **Funcionamento**
O aplicativo roda em um loop buscando os arquivos a serem processados dentro da pasta indicada na pagina "Proposta do aplicativo" localizado nessa Wiki.

O caminho inicial está baseado no diretório padrão "**HOMEPATH**", porém os caminhos finais, de leitura e gravação, podem ser configurados no arquivo "**appsettings.json**" que fica dentro do diretório da aplicação.

O aplicativo informa quando começou o processamento e quantas vezes está sendo executado. Ao final de uma execução ele pergunta se o usuario quer parar com o processamento ou se deseja continuar.


`> Processamento iniciado: 2`
`> Sucess: False - Mensagem: Arquivos Inexistentes`
`> Processamento finalizado.`
`> Deseja encerrar o Aplicativo? (s/n):`


Caso queira encerrar a execução, aperte "s" no teclado e pressione [enter]. A janela voltará para o prompt de comando.
Caso queira continuar, aperte "n" e pressione [enter], ou aguarde o tempo de espera que está configurado para 60000 milessegundos. Essa configuração também está localizada no arquivo "**appsettings.json**".

### **appsettings.json**

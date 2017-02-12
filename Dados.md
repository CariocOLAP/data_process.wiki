## Dados utilizados no processo

### Insumos
Para a realização completa do processo foi necessário utilizar alguns arquivos como insumos. Eles estão listados abaixo com seus respectivos caminhos para download:

* Dados do DataRio. [download](https://github.com/CariocOLAP/data_process/tree/master/data/datario)
* Tabelas de DePara. [download](https://github.com/CariocOLAP/data_process/tree/master/data/extra)
* Dados da Fetranspor. [download](https://github.com/CariocOLAP/data_process/tree/master/data/fetranspor)
* Dados do IBGE. [download](https://github.com/CariocOLAP/data_process/tree/master/data/social)
* Dados de zonas do Rio. [download](https://github.com/CariocOLAP/data_process/tree/master/data/wikipedia)

### Dados processados
##### Dump Base de dados
Após a execução de todo o processo de carregamento e processamento da base analítica, os dados transformados estão disponíveis em forma de um dump PostgreSql, com a modelagem de um Data Warehouse.
Para efetuar o download do arquivo basta clicar [aqui](https://drive.google.com/file/d/0B5GJg6kioyLENXlXMG9wa1h0Mms/view?usp=sharing).

##### Arquivo Power BI
Outra opção de download é o arquivo do Power BI (.pbix) com as visualizações construídas a partir dos dados do Data Warehouse acima. Para que o arquivo funcione é necessário que se tenha instalado na máquina o Power BI Desktop &copy; ou uma conta online da ferramenta. Basta utilizar o arquivo, importando na ferramenta e configurando corretamente a conexão do banco de dados de forma a apontar para o dump disponibilizado acima, já restaurando na sua máquina.
Para efetuar o download do arquivo basta clicar [aqui](https://drive.google.com/file/d/0B5GJg6kioyLEbHB3bndNYW00Y3M/view?usp=sharing)
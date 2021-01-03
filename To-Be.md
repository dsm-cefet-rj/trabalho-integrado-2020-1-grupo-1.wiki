# Arquitetura To-Be

A arquitetura To-Be é uma proposta para melhorar a arquitetura As-Is. Veja abaixo o diagrama de pacotes da arquitetura proposta:

![Imagem1 - Diagrama de Pacotes To-Be](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/wiki-images/trab_arquitetura-To-be.svg)

Acesse o diagrama clicando [aqui](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/wiki-images/trab_arquitetura-To-be.svg)

A tabela a seguir apresenta as modificações sugeridas e suas justificativas.

<table>
<tr>
	<th>Código</th>
	<th>Modificação</th>
	<th>Justificativa</th>
</tr>
<tr>
	<td>SM01</td>
	<td>Remoção do arquivo <a href="https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/backend/src/index.js">index.js</a> que centraliza os modelos.</td>
	<td>Esse tipo de centralização não é necessária, podemos importar cada modelo diretamente onde forem utilizados. Além disso, dificulta a manutenção quando adicionado um novo modelo, para seguir o padrão o arquivo index também deveria ser atualizado.</td>
</tr>
<tr>
	<td>SM02</td>
	<td>Remoção do arquivo <a href="https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/backend/src/controllers/index.js">index.js</a> que centraliza os controladores.</td>
	<td>Esse tipo de centralização não é necessária, podemos importar cada controlador diretamente onde forem utilizados. Além disso, dificulta a manutenção quando adicionado um novo controlador para seguir o padrão o arquivo index também deveria ser atualizado.</td>
</tr>
<tr>
	<td>SM03</td>
	<td>Remoção do arquivo <a href="https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/backend/src/routes/index.js">index.js</a> que centraliza as rotas.</td>
	<td>Esse tipo de centralização não é necessária, podemos importar cada rota diretamente onde forem utilizadas. Além disso, dificulta a manutenção quando adicionado uma nova rota, para seguir o padrão o arquivo index também deveria ser atualizado.</td>
</tr>
<tr>
	<td>SM04</td>
	<td>Remoção do arquivo <a href="https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/tree/main/backend/src/services">index.js</a> que centraliza os serviços.</td>
	<td>Esse tipo de centralização não é necessária, podemos importar cada serviço diretamente onde forem utilizados. Essa centralização juntou serviços com funções completamentes distintas, como por exemplo formatar uma data e verificar existência de rotas. Além disso, dificulta a manutenção quando adicionado um novo serviço, para seguir o padrão o arquivo index também deveria ser atualizado.</td>
</tr>
<tr>
	<td>SM05</td>
	<td>Alterar nomes dos pacotes para nomes que definam suas responsabilidades</td>
	<td>Nomes dos pacotes não refletem claramente as suas responsabilidades (front-end components significa o que quando você lê?)</td>
</tr>
<tr>
	<td>SM06</td>
	<td>Separar responsabilidades nas páginas do front-end</td>
	<td>No front-end os componentes no pacote Pages estão com muitas responsabilidades. Eles fazem o controle da vista e a exibição da mesma. Separar as responsabilidades.</td>
</tr>
<tr>
	<td>SM07</td>
	<td>Redefinir as camadas do back-end</td>
	<td>No back-end os controladores me parecem camada de controle, mas eles recebem elementos da camada de vista como req e resp, e fazem uso deles. As camadas não estão bem definidas no back-end.</td>
</tr>
<tr>
	<td>SM08</td>
	<td>Criar um pacote para centralizar os arquivos do Yup</td>
	<td>Varios usos do yup estão separados em diversos pacotes, validators, rules. Isto é camada de vista, controle ou modelo? Não poderiam ser agrupados estes usos?</td>
</tr>
<tr>
	<td>SM09</td>
	<td>Utilizar o Redux para controlar o estado geral da aplicação</td>
	<td>O estado geral do front-end não é controlado, uma série de benefícios foram perdidos por não utilizarem o Redux.</td>
</tr>
<tr>
	<td>SM10</td>
	<td>Identificar de forma clara onde cada pacote se encontra dentro do um MVC (arquitetura utilizada)</td>
	<td>Muitos pacodes no back-end e no front-end para mim não ficaram claros de que camadas pertenceriam em um MVC.</td>
</tr>
</table>

### Outras modificações

Além das mudanças arquiteturais alguns _code smells_ foram encontrados. Para ver as mudanças sugeridas para esses problemas acesse a [página](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/wiki/To-Be/_edit) referente a eles.
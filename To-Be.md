# Arquitetura To-Be

A arquitetura To-Be é uma proposta para melhorar a arquitetura As-Is. Veja abaixo o diagrama de pacotes da arquitetura proposta:

![Imagem1 - Diagrama de Pacotes To-Be](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/wiki-images/trab_arquitetura-To-be.svg)

Acesse o diagrama clicando [aqui](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/wiki-images/trab_arquitetura-To-be.svg)

A arquitetura As-Is estava bem elaborada e seguindo padrões utilizados no mercado, portanto não houveram muitas modificações. A tabela a seguir apresenta as modificações sugeridas e suas justificativas.

<table>
<tr>
<th>Modificação</th>
<th>Justificativa</th>
</tr>
<tr>
<td>Remoção do arquivo <a href="https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/backend/src/index.js">index.js</a> que centraliza os modelos.</td>
<td>Esse tipo de centralização não é necessária, podemos importar cada modelo diretamente onde forem utilizados. Além disso, dificulta a manutenção quando adicionado um novo modelo, para seguir o padrão o arquivo index também deveria ser atualizado.</td>
</tr>
<tr>
<td>Remoção do arquivo <a href="https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/backend/src/controllers/index.js">index.js</a> que centraliza os controladores.</td>
<td>Esse tipo de centralização não é necessária, podemos importar cada controlador diretamente onde forem utilizados. Além disso, dificulta a manutenção quando adicionado um novo controlador para seguir o padrão o arquivo index também deveria ser atualizado.</td>
</tr>
<tr>
<td>Remoção do arquivo <a href="https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/backend/src/routes/index.js">index.js</a> que centraliza as rotas.</td>
<td>Esse tipo de centralização não é necessária, podemos importar cada rota diretamente onde forem utilizadas. Além disso, dificulta a manutenção quando adicionado uma nova rota, para seguir o padrão o arquivo index também deveria ser atualizado.</td>
</tr>
<tr>
<td>Remoção do arquivo <a href="https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/tree/main/backend/src/services">index.js</a> que centraliza os serviços.</td>
<td>Esse tipo de centralização não é necessária, podemos importar cada serviço diretamente onde forem utilizados. Essa centralização juntou serviços com funções completamentes distintas, como por exemplo formatar uma data e verificar existência de rotas. Além disso, dificulta a manutenção quando adicionado um novo serviço, para seguir o padrão o arquivo index também deveria ser atualizado.</td>
</tr>
</table>

### Outras modificações

Além das mudanças arquiteturais alguns _code smells_ foram encontrados. Para ver as mudanças sugeridas para esses problemas acesse a [página[(https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/wiki/To-Be/_edit) referente a eles.
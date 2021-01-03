# Arquitetura As-Is

### Análise Estrutural do Código

Atualmente o estilo arquitetural do projeto é em Camadas, seguindo o padrao MVC. Abaixo podemos ver o diagrama de pacotes que explicita bem a comunicação entre cada um dos componentes.

![Imagem1 - Diagrama de Pacotes](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/wiki-images/trab_arquitetura-As-Is.svg)

Acesse o diagrama clicando [aqui](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/wiki-images/trab_arquitetura-As-Is.svg)

Para entender melhor a função de cada um desses módulos observe a tabela de responsabilidades abaixo:

<table>
<tr>
<th>Módulo</th>
<th>Responsabilidade</th>
</tr>
<tr>
<td>Models</td>
<td>Esse diretórios guarda a representação das entidades do banco de dados Mongo. Todos os modelos são centralizados em um arquivo index.js que serve para exportar os mesmos para o resto da aplicação.</td>
</tr>
<tr>
<td>Routes</td>
<td>Esse módulo faz a gestão das possíveis rotas disponibilizadas pela aplicação interagindo com a camada de Controllers para realizar as transações necessárias. Todos as rotas são centralizados em um arquivo index.js que serve para exportar os mesmos para o resto da aplicação.</td>
</tr>
<tr>
<td>Controllers</td>
<td>Esse módulo interage com a camda de Models da aplicação para realizar transações no banco de Dados Mongo. Todos os controladores são centralizados em um arquivo index.js que serve para exportar os mesmos para o resto da aplicação.</td>
</tr>
<tr>
<td>Middlewares</td>
<td>Esse módulo serve de fallback para possíveis erros, atuando em cada requisição. Nesta camada são validados os dados passados para aplicação, se a rota acessada está disponível e se houve algum outro erro. Todos os interceptadores são centralizados em um arquivo index.js que serve para exportar os mesmos para o resto da aplicação.</td>
</tr>
<tr>
<td>Pages</td>
<td>Esse módulo é responsável por amazenar as páginas que serão renderizadas na aplicação. As páginas se conectam ao backend para buscar as informações necessárias para criar suas páginas de forma dinâmica.</td>
</tr>
<tr>
<td>Components</td>
<td>Esse módulo guarda pequenos componentes reaproveitaveis em várias páginas, com a finalidade de evitar repetição em código e facilitar a manutenção.</td>
</tr>
<tr>
<td>Render</td>
<td>Esse módulo é responsável por renderizar as páginas solicitadas no cliente. Através da requisição ele identifica qual página deve ser renderizada e insere o conteúdo encontrado no módulo Pages dentro do HTML. Quando outra página é solicitada ele tira o conteúdo inserido antes e adiciona o novo conteúdo, seguindo o conceito de SPA.</td>
</tr>
<tr>
<td>Database</td>
<td>O banco de dados é responsável por armazenar as informações referentes à aplicação, usuários, competições, etc</td>
</tr>
</table>


### Análise do Caso de Uso

O diagrama de comunicação foi elaborado visando representar ordenação estrutural em que as mensagens são trocadas entre os objetos do sistema. Com uma ênfase nos objetos de um caso de uso principal, e suas mensagens.  

Em nosso diagrama de comunicação, tratamos do caso de uso no qual um usuário se inscreve em uma competição do jogo, passamos por todas as etapas desde o cadastro no sistema, explicitando as mensagens ( de 1 a 7) trocadas  entre os objetos do sitema passando pela criação de uma equipe até o momento de inscrição em uma competição.  

Com isso, o nosso objetivo foi demostrado como os componentes em um caso de uso fundamental para a aplicação conversam.  

![Imagem2 - Diagrama de Comunicação](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/wiki-images/Diagrama_de_comunicacao_cadastro_de_equipes.svg)

Acesse o diagrama clicando [aqui](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/wiki-images/Diagrama_de_comunicacao_cadastro_de_equipes.svg)


### Padrões de Projeto Encontrados

Durante a análise de arquitetura as-is alguns padrões de projeto foram encontrados são eles:
- __Builder:__
    O padrão Builder foi encontrado no front-end. Como uma boa prática do framework utilizado, componentes de tela são separados para que possam ser reaproveitados em outras. No projeto isso foi implementado guardando os componentes nesse [diretório](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/tree/main/frontend/src/components).
- __Proxy:__
    O padrão proxy foi utilizado no projeto para validar requisições a API criada através de middlewares de validação.

### Estilos Arquiteturais Encontrados

Durante a análise de arquitetura as-is alguns estilos arquiteturais foram encontrados são eles:
- __Publish-subscribe:__
    O estilo arquitetural publish-subscribe foi utilizado no projeto para realizar a inscrição em uma equipe. Após criado uma equipe outros usuários podem solicitar participar da mesma.
- __Cliente-Servidor:__
    O estilo arquitetural cliente-servidor foi utilizado para conectar o front-end com o back-end, fazendo requisições para a API criada.
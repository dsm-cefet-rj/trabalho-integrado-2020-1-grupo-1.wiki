# Code Smells

Code smells são pátricas que não devem ser seguidas com a finalidade de deixar mais fácil a manutenção e o entendimento do código.
Algumas dessas práticas encontradas no código estão relacionadas abaixo com as devidas soluções.

<table>
    <tr>
        <th>Código</th>
        <th>Problema</th>
        <th>Solução</th>
    </tr>
    <tr>
        <td>CM01</td>
        <td>O arquivo principal do servidor, o <a href="https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/backend/src/index.js">index.js</a>, está muito poluído.</ts>
        <td>Mover as configurações do cors para um arquivo dentro do <a href"https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/tree/main/backend/src/config">diretório de configuração</a>, e do morgan para um arquivo separado no <a href="https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/tree/main/backend/src/middlewares">diretório de middlewares</a>. Isso facilitará o entendimento de todos os módulos utilizados pelo servidor, mostrando apenas as chamadas. Além disso, seguirá o padrão.</td>
    </tr>
    <tr>
        <td>CM02</td>
        <td>Utilização de document.getElementById no REACT.</ts>
        <td>Uma boa prática no REACT é de utilizar estados para guardar as informações de uma página, tal como os valores de um formulário. Um <a href="https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-1/blob/main/frontend/src/pages/editProfile.jsx">exemplo</a> onde foi utilizado.</td>
    </tr>
    <tr>
        <td>CM03</td>
        <td>Imagens Misturadas no Projeto. Atualmente existem pastas para imagens dentro da pasta de componentes, se eles precisarem ser reutilizados poderia ser difícil de encontrar ou até mesmo gerar duplicatas desnecessárias.</ts>
        <td>Criar uma pasta assests para guardas todas imagens utilizadas no projeto.</td>
    </tr>
</table>
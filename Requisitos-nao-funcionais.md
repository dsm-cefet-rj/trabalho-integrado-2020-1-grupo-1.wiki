# Táticas para Projeto de Requisitos Não Funcionais

Essa página indica quais as táticas escolhidas, junto a seus respectivos motivos, para atender requisitos de performance, confiabilidade e segurança.

## 1 - Definição das táticas de segurança
### Objetivo
Definir táticas que farão com que o sistema passe a ter o máximo de controle dos acessos feitos aos recursos do sistema. Para isso, serão identificados os recursos sensíveis e as políticas de segurança para auxiliarem no processo de definição de táticas.

### Dicionário
- Rescurso sensível: recurso sensível é a parte do sistema considerada vulnerável a ataques.
- Ator: software ou pessoa que irá utilizar o recurso.
- Acesso: operação que será feita pelos atores em num determinado recurso.
- Política: definições de regras que ditarão o qual ator pode acessar um determinado recurso.

### Identificando os recursos sensíveis.

Número | Recurso | Sensibilidade 
--- | --- | ---
1 | Área do usuário, Participação em partidas | Não atualização de token durante toda a execução do sistema, permitindo acesso sem uso de senha caso este token seja descoberto
2 | Senha de Login e Cadastro | Possibilidade de criação de senhas fracas
3 | Tráfego de Login e Cadastro | Tráfeco de dados sem criptografia. Este recurso é usado apenas no armazenamento. Isso permite que dados sejam interceptados sem proteção
4 | Confirmação de Login e Cadastro | Atividades de login que ocorrem frequentemente pelo mesmo cliente pode indicar tentativas de login feitas por robôs

### Definindo a política de segurança

--- | Login e cadastro | Área do usuário | Participação em partidas 
--- | --- | --- | --- 
Usuário desvinculado | Acesso completo | Nenhum acesso | Nenhum acesso
Jogador | Acesso completo | Acesso completo | Exceto edições na partida
Admininstrador | Acesso completo | Acesso completo | Acesso completo 

### Definição das táticas
As táticas a seguir levam em conta a política de segurança do tópico anterior e as principais sensibilidades do sistema detectadas na avaliação dos requisitos não funcionais.
- Aplicar princípios de segurança reconhecidos
  - Considerando o número 4 da tabela de Identificação de recursos sensíveis, o princípio de **defesa em profundidade** deve ser aplicado. Isto é, além da validação de primeiro nível que verifica se o usuário adicionou o login e senha corretos, devem ser feitas as seguintes verificações:
    - "Não sou um robô", para evitar que algum programa tente realizar o login por força bruta,
    - Verificação de login único. Neste caso, deve-se garantir por exemplo que o login do user123 está sendo confirmado apenas se nenhum user123 estiver online no sistema.
  - Considerando o número 1 da tabela de Identificação de recursos sensíveis, o princípio de **separação e compartimentação** deveria ser aplicado. Neste caso, a tática proposta é separar as funcionalidades dos administradores do sistema em um serviço separado. Como o privilégio destes atores é alto (possibilidade de alterar dados de partida e manipulações com usuários), o link de acesso deveria ser privado a este tipo de usuário e o serviço deveria ser separado.
  - Considerando os números 2, 3 e 4 da tabela de Identificação de recursos sensíveis, o princípio de **uso de padrões seguros** deveria ser aplicado.
    - A senha deve possuir caracteres numéricos e não numéricos
    - A senha deve ter no mínimo 8 caracteres
    - Os números não devem ser sequenciais
    - Os letras não devem ser sequenciais
    - Os números não devem representar a data de nascimento
- Autenticação dos atores: todo ator do sistema deve ser autenticado com código por email ou telefone. Isso porque não existe nenhum outro nível de garantia que comprove que o ator que está acessando a conta é aquele que realmente deveria realizar o acesso.
- Garantir segredo da informação: Uma das sensibilidades do sistema na área do usuário e partidas é a não atualização de token durante toda a execução do sistema, permitindo acesso sem uso de senha caso este token seja descoberto. Assim a tática proposta é:
  - Modificação do token de acesso de 5 em 5 minutos.
  - Contas sem atividade dentro de 5 minutos devem ser desconectadas e o token deve ser desligado.
  - Contas desconectadas devem se desconectar ao token de acesso. Assim, novos logins geram novos tokens.

## 2 - Definição das táticas de usabilidade
Usabilidade (Total de 16 problemas, 30 ocorrências individuais e 1 ocorrência persistente no sistema inteiro)
- Heurística 1 - 4 ocorrências:
  - O sistema não possui algum tipo de aviso caso esteja carregando dados ou se os dados já foram carregados; 
  - Não existe uma indicação de carregamento da página, como um spinner ou uma barra de carregamento;
  - Tática: adicionar sinais de carregamento para todas as ações realizadas nas páginas.
- Heurística 2 - 2 ocorrências:
  - Uso de jargões que podem não ser conhecidos pelo usuário;
  - Presença de botões com conveniências que podem confundir o usuário;
  - Tática: remover botões ambíguos pra não confundir o usuário.
  - Tática: padronizar os textos utilizados nas páginas. Utilizando palavras de amplo conhecimento ou que deixem claro o que aquele campo representa.
- Heurística 3 - 3 ocorrências:
  - Falta de opções para dar autonomia ao usuário em campos de texto;
  - Tática: Transformar campos de texto em caixas de seleção sempre que possível.
- Heurística 4 - 4 ocorrências:
  - Falta de padronização de leiaute em funcionalidades iguais de itens diferentes;
  - Leiautes iguais em locais próximos para funções completamente distintas;
  - Falta de padrão em datas: datas que devem obrigatoriamente vir depois de outras cronologicamente, se apresentam antes na tela;
  - Tática: Padronizar layouts da aplicação de forma a deixar claro a divisão das funções em cada página.
- Heurística 5 - 7 ocorrências:
  - Campos de data propensos a erro ao permitir selecionar datas impossíveis ou inválidas para a função;
  - Botões com funcionalidades que podem causar um retrabalho ao usuário caso clicados erroneamente não possuem botão de confirmação;
  - Tática: Criar funções de validação de campos para os formulários, verificando as possibilidades de inserir.
  - Tática: Para ações onde não é possível reverter a ação, inserir confirmação de ação.
- Heurística 6 - 2 ocorrências:
  - Dados não permanecem em caso de troca de página, sem confirmação de reenvio de formulário;
  - Tática: criar estados globais que guardem os valores dos formulários em cada página.
- Heurística 7:
  - O sistema é simples e não precisa de atalhos para ferramentas, porém atalhos básicos são presentes no sistema;
  - AVISO: Os atalhos citados nao foram implementados no sistema, eles são implementados no navegador no usuário. Os atalhos citados são comuns nos navegadores e dificilmente confundiram o usuário.
- Heurística 8 - 4 ocorrências e um problema persistente no sistema todo (campos de texto):
  - Botões com pouco contraste com o fundo que estão inseridos, se tornando difíceis de ver;
  - Fontes praticamente invisíveis por falta de contraste com o fundo;
  - Campos de texto sem tamanho flexível e sem maneiras de visualizar todo o campo, o que prejudica o usuário em campos que tendem a receber um alto número de dados;
  - Tática: Inserir funções de acessibilidade que permitam alterar as cores da aplicação e mudar o tamanho da fonte. Além disso para campos de texto que recebam mais de 100 caracteres, utilizar um campo de tamanho flexível.
- Heurística 9 - 3 ocorrências:
  - Mensagens de erro pouco informativas sobre o motivo do problema;
  - Tática: Especificar detalhadamente os erros para que o usuário saiba como não passar por aquele erro novamente.
- Heurística 10 - 1 ocorrência:
  - Funções do sistema são simples, não necessitando de documentação adicional, porém, ocorrência de documentação ambígua em botão.
  - AVISO: A palavra sair é utilizada na maioria dos sistemas para efetuar o logout, o exemplo mostrado dificilmente causará confusão no usuário


## 3 - Definição das táticas de performance
Por ser um sistema relativamente pequeno, a performance ainda não apresenta preocupações na maior parte do sistema. Mesmo assim, as preocupações giram em torno de: responsiveness (velocidade da carga, por exemplo, pedido do usuário), throughput, escalabilidade e joelho de curva (perda de performance do computador). No [Relatório de avaliação](https://docs.google.com/file/d/1hf9YMsUKjTV2AhNwmiRS5PBYle-XAAcN/edit?filetype=msword), pode foram avaliados:
- Comportamento do sistema com mais de 1000 registros
- Performance de carga web
- Performance de carga mobile

Dessas avaliações, chegou-se a conclusão de que o sistema se comporta bem nas aplicações web, mas não no mobile.

A partir das informações dadas na avaliação, as seguintes táticas são propostas:
- Adicionar variáveis sobre o servidor nos testes de performance: para isso, o cenário de teste deve ser descrito mais detalhadamente para que possa identificar que um problema é do sistema e não dos demais componentes externos. Essas descrição pode definir:
  - Processamento do computador
  - Memória RAM do computador
  - Latência da rede
- Distribuir processos no tempo: quando a tela de menu é aberta, as informações de equipe não precisam ser carregadas antes que o usuário clique no botão.
- Priorizar processamento: adicionar ao servidor algorítmos que priorizem o processamento do serviço de cadastro quando muitas requisições de cadastro são detectadas pelo banco de dados dentro de um intervalo de tempo
- Identificar a quantidade máxima de registros do sistema que inviabiliza o seu uso. Uma vez tendo esse valor identificado, soluções como paralelização e distribuição de processamento no tempo podem ser aplicadas para aumentar este núumero. Nesta tática, devemos atualizar este valor a cada sprint.

### Referências
- [Catálogo do Rosanskie Woods](https://www.passeidireto.com/arquivo/83066624/software-systems-architecture-working-with-stakeholders-using-viewpoints-and-per?utm_medium=social&utm_source=whatsapp&utm_content=file).
- [Relatório de avaliação, por Denis Crispe e Fernando Godoy](https://docs.google.com/file/d/1hf9YMsUKjTV2AhNwmiRS5PBYle-XAAcN/edit?filetype=msword)
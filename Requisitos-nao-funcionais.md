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

## 2 - Definição das táticas de confiabilidade

## 3 - Definição das táticas de performance

### Referências
- [Catálogo do Rosanskie Woods](https://www.passeidireto.com/arquivo/83066624/software-systems-architecture-working-with-stakeholders-using-viewpoints-and-per?utm_medium=social&utm_source=whatsapp&utm_content=file).
- [Relatório de avaliação, por Denis Crispe e Fernando Godoy](https://docs.google.com/file/d/1hf9YMsUKjTV2AhNwmiRS5PBYle-XAAcN/edit?filetype=msword)









O objetivo é definir táticas que farão com que o sistema passe a controlar e monitorar quem acessará recursos sensíveis do sistema. De acordo com os testes feitos no [relatório de avaliação](https://docs.google.com/file/d/1hf9YMsUKjTV2AhNwmiRS5PBYle-XAAcN/edit?filetype=msword), foram mapeadas as seguintes preocupações na perspectiva de segurança:
- P1
- P2

A partir disso, concluímos que as partes sensíveis do sistema são X, Y, e Z. Sendo assim, definimos algumas políticas de segurança a serem seguidas a fim de evitar a ocorrência de novos problemas semelhantes. Essas políticas são:
- P1
- P2

Baseado nessas políticas e no sistema, elaboramos as seguintes táticas:
- T1. Por que definimos essa tática?
- T2. Por que definimos essa tática?

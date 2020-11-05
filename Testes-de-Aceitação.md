# Usuário: Jogador
## 1ª História
Eu, enquanto jogador(a), quero criar uma conta no site, para conseguir fazer login no site;
## Critérios de aceitação
### dado: 
um usuário não cadastrado no sistema
### quando: 
preenche, para cada campo, seus dados
### então: 
o sistema cadastra o usuário para que ele possa efetuar o login no site.
***
## 2ª história: 
Eu, enquanto jogador(a), quero encontrar uma equipe para conseguir disputar partidas;
## Critérios de aceitação
### dado: 
que o usuário, enquanto logado no sistema, esteja sem equipe
### quando: 
recebe um link com convite para entrar em uma equipe
### então: 
o sistema cadastra o usuário em uma equipe, tornando-o capaz de disputar partidas com sua nova equipe.
***
## 3ª história: 
Eu, enquanto jogador(a), quero montar uma equipe com meus amigos jogadores para disputar partidas e ter acesso às funcionalidades de um jogador líder;

## Critérios de aceitação 1/2
### dado: 
que o jogador não está em nenhuma equipe
### quando: 
preencher nome e sigla da nova equipe
### então: 
o criador da equipe terá acesso às funcionalidades de administrador da equipe e a equipe estará criada.

## Critérios de aceitação 2/2
### dado: 
que o jogador não está em nenhuma equipe
### quando: 
preencher nome e sigla da nova equipe
### então: 
poderá disputar partidas fazendo parte da equipe criada
***
## 4ª história: 
Eu como jogador(a) gostaria de poder ver os títulos que eu já conquistei em competições passadas;
## Critérios de aceitação
### dado: 
que o usuário venceu competições
### quando: 
estiver na tela pós login(Index)
### então: 
o sistema mostra os títulos que o jogador já conquistou
***
## 5ª história: 
Como jogador(a), eu gostaria de denunciar um hacker na minha competição;
## Critérios de aceitação
### dado: 
que uma partida terminou
### quando: 
o usuário estiver na tela de partida, haverá um botão para denunciar um hacker
### então: 
o sistema notificará ao administrador da competição, que irá analisar a partida e dar um veredito.
***
## 6ª história: 
Como um jogador(a), eu gostaria de ver com quais times a minha equipe irá duelar futuramente;
## Critérios de aceitação
### dado: 
que o jogador está em uma competição ativa
### quando: 
estiver na tela de chaveamento
### então: 
o sistema mostrará as equipes que venceram e avançaram em suas chaves
***
## 7ª história: 
Eu, como usuário gostaria de poder editar minhas informações (menos o email que é imutável);
## Critérios de aceitação
### dado: 
o usuário está cadastrado no sistema e deseja alterar suas informações
### quando: 
o usuário entra na tela de editar perfil, acessada através do menu principal
### então:
o usuário fará alteração em seus dados
***
## 8ª história: 
Eu, como jogador gostaria de poder ver o histórico das competições que eu já joguei;
## Critérios de aceitação
### dado:
o usuário estando em uma das equipes e tendo já disputado alguma competição
### quando: 
o usuário acessa a tela da sua equipe
### então: 
ele terá o histórico de competições da equipe.
***
## 9ª história: 
Eu, como jogador gostaria de poder fazer login para conseguir criar ou entrar em uma equipe, bem como visualizar o perfil de outros jogadores;
## Critérios de aceitação
### dado: 
que o jogador está cadastrado no sistema
### quando: 
digitar as informações necessárias para o login
### então: 
o usuário estará logado, tornando-o apto para usufruir das funcionalidades do sistema
***
## 10ª história: 
Eu, como jogador quero ter a opção de recuperar minha senha caso eu esqueça dela;
## Critérios de aceitação
### dado: 
que o usuário está cadastrado no sistema
### quando: 
informa seu email para retificação de senha
### então: 
será encaminhado um link para alteração
***
## 11ª história: 
Eu,como jogador gostaria de ver o campeonato em que meu time está inscrito
## Critérios de aceitação
### dado: 
que o usuário e sua equipe estão inscritos em uma competição
### quando: 
acessarem a tela de competições, através do menu
### então: 
o sistema apresentará as competições que a equipe está inscrita
***

# Usuário: Jogador líder
## 1ª história: 
Eu, enquanto jogador(a) líder do time, quero poder convidar jogadores para o time;
## Critérios de aceitação 1/2
### dado: 
um jogador previamente cadastrado e com o perfil de Líder de um time
### quando: 
convidar um jogador para a equipe
### então: 
o líder recebe a notificação de que o jogador recebeu o convite
## Critérios de aceitação 2/2
### dado: 
um jogador previamente cadastrado cujo perfil tenha recebido o convite para fazer parte de um time
### quando: 
aceitar o convite
### então: 
o jogador convidado passa a fazer parte do time do líder que o convidou
***
## 2ª história: 
Eu, enquanto jogador(a) líder do time, quero poder remover jogadores do time;
## Critérios de aceitação
### dado: 
um jogador previamente cadastrado e com o perfil de Líder, com 1 ou mais jogadores em seu time
### quando: 
selecionar um jogador para remover de seu time
### então: 
o jogador selecionado é removido do seu time
***
## 3ª história: 
Eu, enquanto jogador(a) líder do time, quero poder aceitar ou rejeitar solicitações de jogadores que queiram entrar na equipe sem o convite;
## Critérios de aceitação 1/2
### dado: 
um jogador previamente cadastrado e com o perfil de Líder de equipe e com solicitações pendentes de outros jogadores para fazerem parte da equipe
### quando: 
Aceitar uma solicitação
### então: 
o jogador solicitante passa a compor a equipe 
## Critérios de aceitação 2/2
### dado: 
um jogador previamente cadastrado e com o perfil de Líder de equipe e com solicitações pendentes de outros jogadores para fazerem parte da equipe
### quando: 
rejeitar uma solicitação
### então: 
a solicitação do jogador é removida da lista de solicitações pendentes 
***
## 4ª história: 
Eu, enquanto jogador(a) líder do time, quero poder enviar para o administrador do campeonato um print do placar da partida jogada pelo meu time para que o mesmo possa validar se minha equipe obteve ou não a vitória;
## Critérios de aceitação 
### dado: 
um jogador previamente cadastrado e com o perfil de Líder de equipe
### quando: 
submeter um print do placar
### então: 
recebe a notificação de que o print foi submetido com sucesso
***
## 5ª história: 
Eu, como jogador líder, quero poder colocar meu time no campeonato desejado;
## Critérios de aceitação 
### dado: 
um jogador previamente cadastrado e com o perfil de Líder de equipe, com um campeonato aberto em fase de inscrições de equipes
## quando: 
inscrever a equipe no campeonato
### então: 
a equipe terá sua inscrição submetida
***
## 6ª história: 
Eu, como jogador principal, gostaria de poder filtrar os campeonatos com as especificações que eu quero;
### dado: 
um jogador previamente cadastrado e com o perfil de Líder de equipe, com um ou mais campeonatos previamente cadastrados
### quando: 
selecionar os filtros desejados
### então: 
visualiza a listagem com os campeonatos filtrados
***

# Usuário: Administrador

## 1ª história: 
Eu, enquanto administrador, quero poder criar um campeonato, para que as equipes possam competir;

## Critérios de aceitação:
### dado: 
que o login foi feito por uma conta cadastrada como administrador
### quando: 
for clicado no botão de “Nova Competição”
### então: 
deve ser encaminhado para uma página de criação de nova competição.
***
## 2ª história: 
Eu, enquanto administrador, devo poder decidir qual das equipes saiu vencedora da partida;
## Critérios de aceitação:
### dado: 
que o login foi feito por uma conta cadastrada como administrador
### quando: 
uma partida for finalizada
### então: 
deve ser possível cadastrar o vencedor.
***
## 3ª história: 
Eu, enquanto administrador, devo receber denúncias de hackers no jogo e poder pausar a competição para averiguar;
## Critérios de aceitação:
### dado: 
que o login foi feito por uma conta cadastrada como administrador
### quando: 
receber denúncias de hackers na partida
### então: 
permitir que seja pausada para averiguação.
***
## 4ª história: 
Eu,como administrador, devo poder mandar mensagens para os integrantes das equipes;
## Critérios de aceitação:
### dado: 
que o login foi feito por uma conta cadastrada como administrador
### quando: 
selecionar uma partida e clicar no botão de “Enviar Mensagem”
### então: 
permitir enviar mensagens que podem ser lidas por todos os integrantes das equipes.





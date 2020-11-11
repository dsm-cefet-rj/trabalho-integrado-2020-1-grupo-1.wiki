# Usuário: Jogador
## 1ª História
Eu, enquanto jogador(a), quero criar uma conta no site, para conseguir fazer login no site;
## Critérios de aceitação
### dado: 
um usuário não cadastrado no sistema
### quando: 
enquanto estiver na tela de cadastro(signup),preencher os seguintes campos obrigatórios de cadastro com dados válidos:
1. Nome(signup_name)
2. Nome de Usuário do League of Legends(signup_username)
3. E-mail(signup_email)
4. Senha(signup_password)
5. Confirmação da senha (valor igual ao campo Senha)(signup_confirm_password)
6. Check de declaração de aceite dos termos de uso e clicar em Cadastrar(cb_policies)
7. Clicar na confirmação de cadastro(btn_signup)
### então: 
o sistema cadastra o usuário e redireciona ele para a tela de login(signin).
***
## 2ª história: 
Eu, enquanto jogador(a), quero encontrar uma equipe para conseguir disputar partidas;
## Critérios de aceitação
### dado: 
que o usuário, enquanto logado no sistema, esteja sem equipe
### quando: 
recebe um link com convite para entrar em uma equipe
### então: 
ao clicar no link, o sistema cadastra o usuário em equipe e adiciona os dados de equipe e data de entrada na equipe na tela principal do usuário.
***
## 3ª história: 
Eu, enquanto jogador(a), quero montar uma equipe com meus amigos jogadores para disputar partidas e ter acesso às funcionalidades de um jogador líder;

## Critérios de aceitação 1/2
### dado: 
que o jogador não está em nenhuma equipe
### quando: 
estiver na página "Criar Equipe"(newTeam) e submeter ao sistema os seguintes dados: nome da equipe(team_name) e sigla(team_initials) e clicar no botão "Criar"(btn_create_team).
### então: 
o sistema irá registrar a equipe, dando ao usuário criador da equipe acesso às funcionalidades de administrador da equipe e adicionará nome e sigla da equipe na tela principal do usuário.

## Critérios de aceitação 2/2
### dado: 
que o jogador não está em nenhuma equipe
### quando: 
estiver na página "Criar Equipe"(newTeam) e submeter ao sistema os seguintes dados: nome da equipe(team_name) e sigla(team_initials) e clicar no botão "Criar"(btn_create_team).
### então: 
o usuário terá cadastrado a equipe no sistema e em sua conta, mostrando os dados da equipe (nome e sigla) em suas partidas.
***
## 4ª história: 
Eu como jogador(a) gostaria de poder ver os títulos que eu já conquistei em competições passadas;
## Critérios de aceitação
### dado: 
que o usuário venceu competições
### quando: 
estiver na tela pós login(Index) e clicar na aba de "titulos"
### então: 
o sistema recupera nome do torneio e data dos títulos obtidos, deixando-os a amostra para o usuário ver.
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
estiver na tela principal da competição
### então: 
o sistema mostrará as equipes que venceram e avançaram em suas chaves
***
## 7ª história: 
Eu, como usuário gostaria de poder editar minhas informações (menos o email que é imutável);
## Critérios de aceitação
### dado: 
o usuário está cadastrado no sistema e deseja alterar suas informações
### quando: 
o usuário entra na tela de editar perfil(editProfile), acessada através do menu principal
### então:
o usuário fará alteração em todos os dados desejados e para submeter a retificação ao sistema, o usuário deve clicar em "salvar"(btn_save) e as informações novas substituirão as antigas.
***
## 8ª história: 
Eu, como jogador gostaria de poder ver o histórico das competições que eu já joguei;
## Critérios de aceitação
### dado:
o usuário estando em uma das equipes e tendo já disputado alguma competição
### quando: 
o usuário clica em "visualizar"(btn_viewTeam), na tela de equipe 
### então: 
O sistema irá buscar nome e data das últimas três competições que a equipe do usuário tenha participado, deixando os dados expostos na aba "Histórico de Competições".
***
## 9ª história: 
Eu, como jogador gostaria de poder fazer login para conseguir criar ou entrar em uma equipe, bem como visualizar o perfil de outros jogadores;
## Critérios de aceitação
### dado: 
que o jogador está cadastrado no sistema
### quando: 
estiver na tela de login(signin), digitar email(lgn_email) e senha(lgn_password) e clicar em "Entrar"(btn_login)
### então: 
o usuário será redirecionado para o Index
***
## 10ª história: 
Eu, como jogador quero ter a opção de recuperar minha senha caso eu esqueça dela;
## Critérios de aceitação 1/2
### dado: 
que o usuário está cadastrado no sistema
### quando: 
ao confirmar a mudança, informa seu email(lgn_email) para retificação de senha
### então: 
será encaminhado um link para alteração

## Critérios de aceitação 2/2
### dado: 
que o usuário está cadastrado no sistema
### quando: 
ao cancelar a mudança
### então: 
será encaminhado de volta para a tela de login(signin)
***
## 11ª história: 
Eu, como jogador gostaria de ver o campeonato em que meu time está inscrito
## Critérios de aceitação
### dado: 
que o usuário e sua equipe estão inscritos em uma competição
### quando: 
acessarem a tela de competições(competition), através do menu(btn_menu) 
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
estiver na tela de Nova Competição(newCompetition), preencher os campos obrigatórios para cadastrar a nova competição:
1. Nome da Competição(competition_name),
2. Sigla(competition_initials),
3. Nivel(competition_level),
4. Data/Horário início(competition_initial_date),
5. Data/Horário fim(competition_final_date),
6. Data/Horário início da inscrição(competition_initial_subscription_date),
7. Data/Horário fim da inscrição(competition_final_subscription_date),
8. Premiação(competition_rewards),
9. Regras(competition_rules)   

e clicar em Enviar(btn_create_competition)
### então: 
a competição é criada e a tela é redirecionada para a tela da Sua Competição(myCompetition)
***
## 2ª história: 
Eu, enquanto administrador, devo poder decidir qual das equipes saiu vencedora da partida;
## Critérios de aceitação:
### dado: 
que o login foi feito por uma conta cadastrada como administrador e está na tela da Sua Competição(myCompetition)
### quando: 
uma partida for finalizada e o print for colocado no Ver print(btn_see_print), deve ser clicado no botão do time vencedor, Time 1(btn_winner_1) ou Time 2(btn_winner_2).
### então: 
o vencedor é cadastrado e avança de fase.
***
## 3ª história: 
Eu, enquanto administrador, devo receber denúncias de hackers no jogo e poder pausar a competição para averiguar;
## Critérios de aceitação:
### dado: 
que o login foi feito por uma conta cadastrada como administrador e está na tela da Sua Competição(myCompetition)
### quando: 
receber denúncias de hackers na partida e clicar no botão de Pausar competição(my_comp_pause) localizado em Ações do administrador
### então: 
a competição deve ser pausada para averiguar as denúncias.
***
## 4ª história: 
Eu,como administrador, devo poder mandar mensagens para os integrantes das equipes;
## Critérios de aceitação:
### dado: 
que o login foi feito por uma conta cadastrada como administrador e está na tela da Sua Competição(myCompetition)
### quando: 
selecionar uma partida e clicar no botão de Enviar mensagem(my_comp_send_message) localizado em Ações do administrador
### então: 
abre o chat para enviar mensagens que podem ser lidas por todos os integrantes das equipes.





# API SuperPlayer
API RESTful Criada utilizando o framework Node.js com express utilizando banco de dados MongoDB Atlas.

## Fluxo de Mensagens e Operações a Partir das Requisições do Front-End
### Criação de conta:
O front-end deve enviar através de um comando POST na Rota ```/register```, o seguinte objeto:
```json
{
	"name":"userName",
	"email":"userMail@anyDomain.com",
	"password":"userSenha",
	"profileImage":"encodedBitArrayOfImage",
	"trainer":"profileType"
}
```
- Com essas informações a API verifica se já existe um usuário com esse e-mail, e caso não haja, criará este usuário na sua base dados. Se tudo der certo ela retornará o seguinte objeto:
```json
{
  "user": {
    "_id": "Object ID",
    "name": "userName",
    "email": "userMail@anyDomain.com",
    "profileImage":"encodedBitArrayOfImage",
    "trainer": "profileType",
    "createdAt": "dataOfCreateProfile",
    "__v": 0
  },
  "token": "JWT_authenticate_token"
}
```
### Login em Conta:
O front-end deve enviar através de um comando POST na Rota ```/authenticate```, o seguinte objeto.
```json
{
	"email":"userMail@anyDomain.com",
	"password":"userSenha"
}
```
- Com essas informações a API buscará em sua base dados se o usuário existe e se a senha informada está correta e se tudo der certo ela retornará o seguinte objeto:
```json
{
  "user": {
    "_id": "Object ID",
    "name": "userName",
    "email": "userMail@anyDomain.com",
    "profileImage":"encodedBitArrayOfImage",
    "trainer": "profileType",
    "createdAt": "dataOfCreateProfile",
    "__v": 0
  },
  "token": "JWT_authenticate_token"
}
```
### Recuperação de Senha:
- (1°Passo) Solicitação do token para recuperação da senha: O front-end deve enviar através de um comando POST na Rota ```/authenticate/forgot_passoword```, o seguinte objeto:
```json
{
	"email":"userMail@anyDomain.com"
}
```
Com essa informação a API buscará em sua base dados se o usuário existe e se tudo der certo ela enviará um token para o e-mail cadastrado desse usuário.

- (2°Passo) Utilização do token para recuperação da senha: O front-end deve enviar através de um comando POST na Rota ```/authenticate/reset_password```, o seguinte objeto:
```json
{
	"email":"userMail@anyDomain.com",
	"token":"emailResetToken",
	"password":"newUserPassword"
}
```
Com essas informações a API buscará em sua base dados se o usuário existe e se o token está valido, se tudo der certo ela atualiza o banco de dados com a nova senha.
### Deleção de Conta:
O front-end deve enviar um comando DELETE com o header token contendo um JWT_authenticate_token válido na Rota ```/register```.
- Com as informações da seção a API buscará em sua base dados se o usuário existe e o deleta da base de dados, caso ele seja um trainer seu perfil também é deletado do banco de dados. Se tudo der certo, será retornado o seguinte objeto:
```json
{
  "status": "OK"
}
```
### Pesquisa por Trainers na Platforma:
O front-end deve enviar um comando GET com a query term contendo o termo da pesquisa feita na Rota ```/search```.
- Com essa informação a API buscará em sua base dados perfis trainer onde o termo pesquisado aparece. Cada vez encontrado, ela retornará o seguinte objeto:
```json
{
  "searchAns": [
    {
      "_id": "Object_ID",
      "user": "TrainerUserObject_ID",
      "name": "trainerName",
      "email": "trainerMail@anyDomain.com",
      "profileImage":"encodedBitArrayOfImage",
      "role": "trainerInformation_role",
      "about": "trainerInformation_about",
      "teaching": "trainerInformation_teaching",
      "cash": "trainerInformation_requiredCash",
      "for_players": "trainerInformation_playerType",
      "trainer_mod": "trainerInformation_mod",
      "desccription": "trainerInformation_description",
      "editedAt": "lastEditDate",
      "__v": 0
    },
    ...
  ]
}
```
### Visualização de Perfil Trainer:
O front-end deve enviar um comando GET na Rota ```/trainer/TrainerUserObject_ID```.
- Com essa informação, a API buscará em sua base dados o perfil trainer solicitado e se tudo der certo ela retornará o seguinte objeto:
```json
{
  "trainerProfile": {
      "_id": "Object_ID",
      "user": "TrainerUserObject_ID",
      "name": "trainerName",
      "email": "trainerMail@anyDomain.com",
      "profileImage":"encodedBitArrayOfImage",
      "role": "trainerInformation_role",
      "about": "trainerInformation_about",
      "teaching": "trainerInformation_teaching",
      "cash": "trainerInformation_requiredCash",
      "for_players": "trainerInformation_playerType",
      "trainer_mod": "trainerInformation_mod",
      "desccription": "trainerInformation_description",
      "editedAt": "lastEditDate",
      "__v": 0
  },
  "comments": [
    {
      "_id": "Object_ID",
      "name": "userName",
      "email": "userMail@anyDomain.com",
      "assignedTo": "TrainerUserObject_ID",
      "message": "userComment",
      "id_comment": "IdToken",
      "createdAt": "date",
      "__v": 0
    },
    ...
  ]
}
```
### Envio de requisição de interesse em aulas:
O front-end deve enviar um comando POST com o header token contendo um JWT_authenticate_token válido na Rota ```/trainer/TrainerUserObject_ID/request```, contendo o seguinte objeto:
```json
{
  "observations":"UserObsInRequest"
}
```
- Com essas informações e as da seção, a API buscará em sua base dados as informações do usuário e verifica se ele não tem requisições pendentes, caso tudo der certo a requisição é postada para o trainer e o seguinte objeto é retornado:
```json
{
  "_id": "Object_ID",
  "name": "userName",
  "email": "userMail@anyDomain.com",
  "assignedTo": "TrainerUserObject_ID",
  "observations": "UserObsInRequest",
  "createdAt": "date",
  "__v": 0
}
```
### Envio de Comentários para um Trainer:
O front-end deve enviar um comando POST com o header token contendo um JWT_authenticate_token válido na Rota ```/trainer/TrainerUserObject_ID/evaluate```, contendo o seguinte objeto:
```json
{
  "message":"UserComment"
}
```
- Com essas informações e as da seção, a API buscará em sua base dados as informações do usuário e atribuirá um token a esse comentário. Caso tudo der certo o comentário é postado no perfil do trainer e o seguinte objeto é retornado:
```json
{
"comment":{
  "_id": "Object_ID",
  "name": "userName",
  "email": "userMail@anyDomain.com",
  "assignedTo": "TrainerUserObject_ID",
  "message": "UserComment",
  "id_comment": "CommentToken",
  "createdAt": "date",
  "__v": 0
  }
}
```
### Criação de Perfil de Trainer:
O front-end deve enviar um comando POST com o header token contendo um JWT_authenticate_token válido na Rota ```/maketrainer```, contendo o seguinte objeto:
```json
{
  "role": "trainerInformation_role",
  "about": "trainerInformation_about",
  "teaching": "trainerInformation_teaching",
  "cash": "trainerInformation_requiredCash",
  "for_players": "trainerInformation_playerType",
  "trainer_mod": "trainerInformation_mod",
  "desccription": "trainerInformation_description",
}
```
- Com essas informações e as da seção, a API buscará em sua base dados as informações do usuário, verificará se ele já não é trainer, e se não for, atualizará o perfil, criará o perfil trainer na base de dados e o seguinte objeto será retornado:
```json
{
  "tProfile": {
    "_id": "Object_ID",
    "user": "TrainerUserObject_ID",
    "name": "trainerName",
    "email": "trainerMail@anyDomain.com",
    "role": "trainerInformation_role",
    "about": "trainerInformation_about",
    "teaching": "trainerInformation_teaching",
    "cash": "trainerInformation_requiredCash",
    "for_players": "trainerInformation_playerType",
    "trainer_mod": "trainerInformation_mod",
    "desccription": "trainerInformation_description",
    "editedAt": "date",
    "__v": 0
  }
}
```
### Edição de Perfil Trainer:
O front-end deve enviar um comando POST com o header token contendo um JWT_authenticate_token válido na Rota ```/user/trainer/edit```, contendo o seguinte objeto:
```json
{
  "role": "newTrainerInformation_role",
  "about": "newTrainerInformation_about",
  "teaching": "newTrainerInformation_teaching",
  "cash": "newTrainerInformation_requiredCash",
  "for_players": "newTrainerInformation_playerType",
  "trainer_mod": "newTrainerInformation_mod",
  "desccription": "newTrainerInformation_description",
}
```
- Com essas informações e as da seção, a API buscará em sua base dados as informações do usuário, verificará se ele é trainer, buscará as informações do seu perfil Trainer e o atualizará na base de dados, retornando o seguinte objeto:
```json
{
  "tProfile": {
    "_id": "Object_ID",
    "user": "TrainerUserObject_ID",
    "name": "trainerName",
    "email": "trainerMail@anyDomain.com",
    "role": "newTrainerInformation_role",
    "about": "newTrainerInformation_about",
    "teaching": "newTrainerInformation_teaching",
    "cash": "newTrainerInformation_requiredCash",
    "for_players": "newTrainerInformation_playerType",
    "trainer_mod": "newTrainerInformation_mod",
    "desccription": "newTrainerInformation_description",
    "editedAt": "date",
    "__v": 0
  }
}
```
### Visualiição de Requisições:
O front-end deve enviar um comando GET com o header token contendo um JWT_authenticate_token válido na Rota ```/user/trainer/requests```.
- Com as informações da seção, a API buscará em sua base dados as informações do usuário e verificará se ele é trainer, caso seja, buscará no banco de dados as requisições assinaladas para ele, retornando o seguinte objeto:
```json
[
  {
  "_id": "Object_ID",
  "name": "userName",
  "email": "userMail@anyDomain.com",
  "assignedTo": "TrainerUserObject_ID",
  "observations": "UserObsInRequest",
  "createdAt": "date",
  "__v": 0
  },
  ...
]
```
### Deleção de Comentários: 
O front-end deve enviar um comando DELETE com o header token contendo um JWT_authenticate_token válido na Rota ```/trainer/evaluate/CommentToken```.
- Com as informações da seção, a API buscará em sua base dados se foi o usuário que fez o comentário ou se ele é trainer do perfil destino, em caso afirmativo, ela deleta o comentário da base de dados e, se tudo der certo, retorna o seguinte objeto:
```json
{
  "status": "OK"
}
```
### Deleção de Requisições de aulas:
O front-end deve enviar um comando DELETE com o header token contendo um JWT_authenticate_token válido na Rota ```/trainer/request/TrainerUserObject_ID```.
- Com as informações da seção, a API buscará em sua base dados se foi o usuário que fez a requisição ou se ele é trainer do perfil destino, sendo um deles, ela deleta a requisição da base de dados e, se tudo der certo, ela retornará o seguinte objeto:
```json
{
  "status": "OK"
}
```
### Deleção de Perfil Trainer:
O front-end deve enviar um comando DELETE com o header token contendo um JWT_authenticate_token válido na Rota ```/maketrainer```.
- Com as informações da seção, a API buscará em sua base dados se o usuário é trainer, se for, ela deleta seu perfil trainer e coloca o campo trainer para false na tabela user. Se tudo der certo, ela retornará o seguinte objeto:
```json
{
  "status": "OK"
}
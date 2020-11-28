## Tabelas Criadas Para a Aplicação

### User:

|Atributo | presença nos parâmetros de criação|descrição| valor Padrão| Flags|
|--------|----------|---------|-------------|------|
|name | Obrigatória| Nome do usuário| - | - |
|email | Obrigatória| Email do usuário| - | Unique/Primary key |
|profileImage| opcional| stringBit codificada da imagem de perfil do usuário| imagem de um joystick com fundo roxo | - |
|trainer| opcional| boleano que define qual o tipo de perfil do usuário e se há outras tabelas relacionadas a ele | false | - |
|password | Obrigatória| Hash criptografado da senha de login do usuário| - | Not Select|
|passwordResetToken| Opcional| Token usado para controlar a requisição de recuperação de senha| Undefined |  Not Select|
|passwordResetExpires| Opcional| Marção de tempo usado para controlar a validade de tokens de recuperação de senha| Undefined |  Not Select|
|createdAt| Opcional| Marcação de tempo de quando a tupla foi inserida na tabela| Timestamp da criação| - |

- **OBS:** por padrão o MongoDB tem um atributo ```_id``` que identifica unicamente cada tupla de uma tabela, usaremos esse identificador para relacionar tuplas de tabelas diferentes, que remetem ao mesmo usuário, estaremos nos referindo a ele como ```userId``` daqui por diante.

### Comment:

|Atributo | presença nos parâmetros de criação |descrição| valor Padrão| Flags|
|--------|----------|---------|-------------|------|
|name | *Opcional| Nome do usuário que escreveu a avaliação| - | - |
|email| *Opcional| Email do usuário que escreveu a avaliação| - | - |
|id_comment| Obrigatória| identificador único do comentário | - | Unique/Primary key |
|ranking| Obrigatória| Nota entre 0 e 5 atribuída pelo usuário| - | - |
|message| Obrigatória| comentário de experiência do usuário com o treinador | - | - |
|assignedTo| Obrigatória| ```userId``` do treinador que o comentário é atribuído | -| -|
|createdAt| Opcional| Marcação de tempo de quando a tupla foi inserida na tabela| Timestamp da criação| - |

*Opcional: Antes da inserção é feita uma busca na tabela de usuários e os dados obtidos são usados para preencher essa tabela. 

### Interested:

|Atributo | presença nos parâmetros de criação |descrição| valor Padrão| Flags|
|--------|----------|---------|-------------|------|
|name | Obrigatória| Nome do usuário que está interessado | - | - |
|email| Obrigatória| Email do usuário que está interessado | - | - |
|id_request| Obrigatória| identificador único do comentário | - | Unique/Primary key |
|status| Obrigatória| Define o status do andamento da requisição| - | - |
|observations| Opcional| Observações do usuário para melhor entendimento e correspondência do treinador | - | - |
|assignedTo| Obrigatória| ```userId``` do treinador que o usuário está requisitando | -| -|
|createdAt| Opcional| Marcação de tempo de quando a tupla foi inserida na tabela| Timestamp da criação| - |

### TrainerProfile:
|Atributo | presença nos parâmetros de criação |descrição| valor Padrão| Flags|
|--------|----------|---------|-------------|------|
|user| Obrigatória|  ```userId``` do treinador | - | - |
|name | *opcional| Nome do usuário presente na tabela user relacionada | - | - |
|email| *opcional| Email do usuário presente na tabela user relacionada | - |Unique/Primary key|
|profileImage| *opcional| stringBit codificada da imagem de perfil presente na tabela user relacionada| - | - |
|role| Obrigatória| descrição de função como treinador | - | - |
|about| Obrigatória| descrição de sua atuação como jogador| - | - |
|teaching| Obrigatória| assuntos de interesse em ensinar | - | - |
|classTitle| Obrigatória| resumo de seu perfil | -| -|
|forPlayers| Obrigatória| tipos de jogadores desejados para serem treinados | -| -|
|trainerMod| Obrigatória| como são organizadas as aulas| -| -|
|description| Obrigatória| descrição adicional de seu perfil, conquistas e interesses como jogador| -| -|
|editedAt| Opcional| Marcação de tempo de quando a tupla foi inserida na tabela| Timestamp da ultima edição | - |

*Opcional: Antes da inserção é feita uma busca na tabela de usuários e os dados obtidos são usados para preencher essa tabela. 
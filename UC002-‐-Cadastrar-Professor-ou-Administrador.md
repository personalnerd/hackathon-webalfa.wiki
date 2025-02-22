## Descrição
Permite que usuários administradores possam cadastrar administradores ou professores no sistema.

## Perfil
- Administrador

## Pré-Condições
- Usuário Administrador devidamente cadastrado ([UC002](https://github.com/personalnerd/hackathon-webalfa/wiki/UC002-%E2%80%90-Cadastrar-Professor-ou-Administrador)) e autenticado no sistema ([UC003](https://github.com/personalnerd/hackathon-webalfa/wiki/UC003-%E2%80%90-Acessar-o-sistema)).

## Caminhos no sistema
- Página inicial > Acessar > Novo Cadastro
- Página Inicial > Acessar > Área do Administrador > Novo Cadastro

## Fluxo Principal
1. Administrador preenche os campos: nome completo, nome de usuário e senha.
2. Escolhe o tipo de cadastro "Professor" ou "Administrador".
3. Clica no botão "Cadastrar".
4. O sistema exibe uma página com a mensagem de cadastro efetuado com sucesso, informando o nome do cadastro e o nome de usuário, e os botões "Voltar para a lista" e "Novo Cadastro".

## Fluxo de exceção 1
1. Administrador não preenche nenhum campo ou não preenche todos os campos.
2. Clica no botão "Cadastrar".
3. O formulário exibe uma mensagem de validação "Preencha este campo" no primeiro campo não preenchido.
4. O formulário permanece aberto e o cadastro não é efetuado.

## Fluxo de exceção 2
1. Usuário preenche os campos com um nome de usuário já existente
2. Clica no botão "Cadastrar"
3. O sistema exibe uma página com a mensagem de que o nome de usuário já existe e os botões "Voltar para a lista" e "Novo Cadastro".
4. O cadastro não é efetuado.

## Versão BDD
### Fluxo Principal
- DADO que sou um usuário do tipo Administrador
- QUANDO eu acesso o formulário de novo cadastro
  - E preencho os campos: nome completo, nome de usuário e senha
  - E escolho o tipo de cadastro "Professor"
    - OU escolho o tipo de cadastro "Administrador"
  - E clico no botão "Cadastrar"
- ENTÃO o sistema exibe uma página com a mensagem de cadastro efetuado com sucesso
  - E informa o nome do cadastro e o nome do usuário
  - E exibe os botões "Voltar para a lista" e "Novo Cadastro"

### Fluxo de exceção 1
- DADO que sou um usuário do tipo Administrador
- QUANDO eu acesso o formulário de novo cadastro
  - E eu não preencho nenhum campo
    - OU ou não preencho todos os campos
  - E clico no botão "Cadastrar"
- ENTÃO o formulário exibe uma mensagem de validação "Preencha este campo" no primeiro campo não preenchido
  - E o formulário permanece aberto
  - E o cadastro não é efetuado

### Fluxo de exceção 2
- DADO que sou um usuário do tipo Administrador
- QUANDO eu acesso o formulário de novo cadastro
  - E preencho os campos com um nome de usuário já existente
  - E clico no botão "Cadastrar"
- ENTÃO o sistema exibe uma página com a mensagem de que o nome de usuário já existe
  - E exibe os botões "Voltar para a lista" e "Novo Cadastro"
  - E o cadastro não é efetuado

## Regras de Negócio
- Todos os campos são obrigatórios
- O campo "Tipo de Cadastro" já está selecionado com a opção "Aluno".
- Se o usuário for Administrador, o campo "Tipo de Cadastro" exibe as opções "Administrador", "Professor" e "Aluno".
- Se o usuário for Professor, o campo "Tipo de Cadastro" exibe somente a opção "Aluno".
- Somente Administradores podem cadastrar professores e outros administradores.

## Telas
Formulário vazio:

![image](https://github.com/user-attachments/assets/813a9536-2c88-40aa-be29-0222b6dd9696)

Validação do formulário:

![image](https://github.com/user-attachments/assets/588abdf7-952a-4953-a5dd-ee20b1dabb75)

Formulário preenchido:

![image](https://github.com/user-attachments/assets/c0319592-9920-4513-a709-095a1f37f9e9)

Cadastro de administrador concluído com sucesso:

![image](https://github.com/user-attachments/assets/377143f8-2c6f-4cb0-bf03-4f89fe1f86fd)

Cadastro de professor concluído com sucesso:

![image](https://github.com/user-attachments/assets/e0aba5bc-19a4-4fda-b016-3d3f4cbe7c92)

Usuário já existente:

![image](https://github.com/user-attachments/assets/f369b142-7015-4796-9f6c-3a487e7f518f)

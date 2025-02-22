## Descrição
Permite que usuários administradores e professores possam cadastrar alunos no sistema.

## Perfis
- Administrador
- Professor

## Pré-Condições
- Administrador ou professor devidamente cadastrado ([UC002](https://github.com/personalnerd/hackathon-webalfa/wiki/UC002-%E2%80%90-Cadastrar-Professor-ou-Administrador)) e autenticado no sistema ([UC003](https://github.com/personalnerd/hackathon-webalfa/wiki/UC003-%E2%80%90-Acessar-o-sistema)).

## Caminho no sistema
- Página inicial > Acessar > Novo Cadastro

## Fluxo Principal
1. Usuário preenche os campos: nome completo, nome de usuário e senha.
2. Escolhe o tipo de cadastro "Aluno".
3. Clica no botão "Cadastrar".
4. O sistema exibe uma página com a mensagem: "Novo Aluno cadastrado com sucesso", informando o nome do aluno e o nome do usuário cadastrado, e os botões "Voltar para a lista" e "Novo Cadastro".

## Fluxo de exceção 1
1. Usuário não preenche nenhum campo ou não preenche todos os campos.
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
- DADO que sou um usuário do tipo Professor
  - OU que eu sou um usuário do tipo Administrador
- QUANDO eu acesso o formulário de novo cadastro
  - E preencho os campos: nome completo, nome de usuário e senha
  - E escolho o tipo de cadastro "Aluno"
  - E clico no botão "Cadastrar"
- ENTÃO o sistema exibe uma página com a mensagem: "Novo Aluno cadastrado com sucesso"
  - E informa o nome do aluno e o nome do usuário cadastrado
  - E exibe os botões "Voltar para a lista" e "Novo Cadastro"

### Fluxo de exceção 1
- DADO que sou um usuário do tipo Professor
  - OU que eu sou um usuário do tipo Administrador
- QUANDO eu acesso o formulário de novo cadastro
  - E eu não preencho nenhum campo
    - OU ou não preencho todos os campos
  - E clico no botão "Cadastrar"
- ENTÃO o formulário exibe uma mensagem de validação "Preencha este campo" no primeiro campo não preenchido
  - E o formulário permanece aberto
  - E o cadastro não é efetuado

### Fluxo de exceção 2
- DADO que sou um usuário do tipo Professor
  - OU que eu sou um usuário do tipo Administrador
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

Cadastro concluído com sucesso:

![image](https://github.com/user-attachments/assets/e3cd407e-056d-4d61-8247-2269f92c39f1)

Usuário já existente:

![image](https://github.com/user-attachments/assets/f369b142-7015-4796-9f6c-3a487e7f518f)

## Descrição
Permite que usuários possam se autenticar no sistema.

## Perfis
- Administrador
- Professor
- Aluno

## Pré-Condições
- Usuário devidamente cadastrado. [UC001](https://github.com/personalnerd/hackathon-webalfa/wiki/UC001-%E2%80%90-Cadastrar-Aluno), [UC002](https://github.com/personalnerd/hackathon-webalfa/wiki/UC002-%E2%80%90-Cadastrar-Professor-ou-Administrador)

## Caminho no sistema
- Página inicial

## Fluxo Principal - Aluno
1. Usuário clica no botão "Acessar".
2. Preenche os campos: nome de usuário e senha.
3. Clica no botão "Entrar".
4. O sistema exibe a página "Registro Individual" do aluno.

## Fluxo Principal - Professor ou Administrador
1. Usuário clica no botão "Acessar".
2. Preenche os campos: nome de usuário e senha.
3. Clica no botão "Entrar".
4. O sistema exibe a página Dashboard com a lista de alunos cadastrados e o botão "Área do Administrador".

## Fluxo de exceção 1
1. Usuário clica no botão "Acessar".
2. Não preenche nenhum campo ou não preenche todos os campos.
3. Clica no botão "Entrar".
4. O formulário exibe uma mensagem de validação "Preencha este campo" no primeiro campo não preenchido.
5. O formulário permanece aberto.

## Fluxo de exceção 2
1. Usuário clica no botão "Acessar".
2. Preenche os campos com um nome de usuário inexistente ou com a senha errada
2. Clica no botão "Entrar"
3. O sistema fecha a modal de acesso e permanece na página inicial.

## Versão BDD
### Fluxo Principal - Aluno
- DADO que eu sou um usuário do tipo Aluno
- QUANDO eu clico no botão "Acessar"
  - E preencho os campos: nome de usuário e senha
  - E clico no botão "Entrar"
- ENTÃO o sistema exibe a página "Registro Individual" com os meus dados

### Fluxo Principal - Professor ou Administrador
- DADO que eu sou um usuário do tipo Professor
  - OU que eu sou um usuário do tipo Administrador
- QUANDO eu clico no botão "Acessar"
  - E preencho os campos: nome de usuário e senha
  - E clico no botão "Entrar"
- ENTÃO o sistema exibe a página Dashboard com a lista de alunos cadastrados
  - E exibe o botão "Área do Administrador"

### Fluxo de exceção 1
- DADO que eu sou um usuário do tipo Professor
  - OU que eu sou um usuário do tipo Administrador
  - OU que eu sou um usuário do tipo Aluno
- QUANDO eu clico no botão "Acessar"
  - E não preencho nenhum campo ou não preencho todos os campos
  - E clico no botão "Entrar"
- ENTÃO o formulário exibe uma mensagem de validação "Preencha este campo" no primeiro campo não preenchido
  - E o formulário permanece aberto

### Fluxo de exceção 2
- DADO que eu sou um usuário do tipo Professor
  - OU que eu sou um usuário do tipo Administrador
  - OU que eu sou um usuário do tipo Aluno
- QUANDO eu clico no botão "Acessar"
  - E preencho os campos com um nome de usuário inexistente
    - OU preencho os campos com a senha errada
  - E clico no botão "Entrar"
- ENTÃO o sistema fecha a modal de acesso
  - E permanece na página inicial

## Regras de Negócio
- Todos os campos são obrigatórios
- Se o usuário for Administrador ou Professor, é levado para a tela de Dashboard com a lista de alunos
- Se o usuário for Aluno, é levado para a página de Registro Individual de seu próprio usuário

## Telas
Página inicial:

![image](https://github.com/user-attachments/assets/d7a3eb41-79d5-49c3-a53c-f810df5cd7a3)

Formulário vazio:

![image](https://github.com/user-attachments/assets/c5c65f71-d10d-4c10-9350-fe62d7ad2826)

Validação do formulário:

![image](https://github.com/user-attachments/assets/820fc109-d1d7-4cdf-97be-bb2ef8e1cc3a)

Formulário preenchido:

![image](https://github.com/user-attachments/assets/e175d896-69ce-42ff-ae82-91e48241c237)

Dashboard:

![image](https://github.com/user-attachments/assets/d5b2977e-1cb0-4117-86c4-6d27979ca10c)

Página Registro Inividual:

![image](https://github.com/user-attachments/assets/79664501-600f-42e4-ae02-673261490fa7)

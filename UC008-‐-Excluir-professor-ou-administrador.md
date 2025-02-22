## Descrição
Permite que usuários excluam cadastros de alunos.

## Perfis
- Administrador
- Professor
- Aluno

## Pré-Condições
- Usuário devidamente cadastrado ([UC001](https://github.com/personalnerd/hackathon-webalfa/wiki/UC001-%E2%80%90-Cadastrar-aluno), [UC002](https://github.com/personalnerd/hackathon-webalfa/wiki/UC002-%E2%80%90-Cadastrar-Professor-ou-Administrador)) e autenticado no sistema ([UC003](https://github.com/personalnerd/hackathon-webalfa/wiki/UC003-%E2%80%90-Acessar-o-sistema)).

## Caminho no sistema
- Página inicial > Acessar > Registro Individual

## Fluxo Principal - Administrador ou Professor
1. O usuário clica no botão "Excluir cadastro", ícone de lixeira que fica acima do botão "Novo registro"
2. O sistema exibe um alerta confirmando a exclusão e informando que os dados serão excluídos e não será possível a recuperação. 
3. O usuário clica em "Ok".
4. O sistema retorna para o Dashboard, exibindo a lista de alunos.

## Fluxo Principal - Aluno
1. O usuário clica no botão "Excluir cadastro", ícone de lixeira que fica acima do botão "Novo registro"
2. O sistema exibe um alerta confirmando a exclusão e informando que os dados serão excluídos e não será possível a recuperação. 
3. O usuário clica em "Ok".
4. O sistema retorna para a Página Inicial, onde o usuário não está mais autenticado.

## Fluxo de exceção
1. O usuário clica no botão "Excluir cadastro", ícone de lixeira que fica acima do botão "Novo registro"
2. O sistema exibe um alerta confirmando a exclusão e informando que os dados serão excluídos e não será possível a recuperação. 
3. O usuário clica em "Cancelar".
4. O alerta é fechado, a página continua aberta, sem alteração.

## Regras de Negócio
- Administradores e professores podem excluir todos os alunos.
- Alunos podem excluir sua própria conta.

## Telas
Botão Excluir Cadastro:

![image](https://github.com/user-attachments/assets/9421c3bf-d63b-48c0-94c3-a4e4a6190fa4)

Alerta de exclusão:

![image](https://github.com/user-attachments/assets/2f98ab7a-659c-4207-88ec-2a5cc4b23676)

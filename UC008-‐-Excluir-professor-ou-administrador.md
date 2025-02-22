## Descrição
Permite que usuários administradores excluam cadastros de professores e administradores.

## Perfil
- Administrador

## Pré-Condições
- Usuário administrador devidamente cadastrado ([UC002](https://github.com/personalnerd/hackathon-webalfa/wiki/UC002-%E2%80%90-Cadastrar-Professor-ou-Administrador)) e autenticado no sistema ([UC003](https://github.com/personalnerd/hackathon-webalfa/wiki/UC003-%E2%80%90-Acessar-o-sistema)).

## Caminho no sistema
- Página inicial > Acessar > Área do Administrador > Histórico do usuário

## Fluxo Principal
1. O administrador clica no botão "Excluir cadastro", ícone de lixeira que fica acima do botão "Novo registro"
2. O sistema exibe um alerta confirmando a exclusão e informando que os dados serão excluídos e não será possível a recuperação. 
3. O administrador clica em "Ok".
4. O sistema retorna para o Dashboard, exibindo a lista de alunos.

## Fluxo de exceção
1. O administrador clica no botão "Excluir cadastro", ícone de lixeira que fica acima do botão "Novo registro"
2. O sistema exibe um alerta confirmando a exclusão e informando que os dados serão excluídos e não será possível a recuperação. 
3. O administrador clica em "Cancelar".
4. O alerta é fechado, a página continua aberta, sem alteração.

## Regras de Negócio
- Apenas administradores podem excluir outros administradores e professores.
- O usuário admin (id 1) não pode ser excluído e não é exibido na lista de Administradores.

## Telas
Botão Excluir Cadastro:

![image](https://github.com/user-attachments/assets/0cdbf56e-63ff-48ec-a495-d1163f6f95cd)
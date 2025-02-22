## Descrição
Permite que usuários excluam os registros gravados.

## Perfis
- Administrador
- Professor
- Aluno

## Pré-Condições
- Usuário devidamente cadastrado ([UC001](https://github.com/personalnerd/hackathon-webalfa/wiki/UC001-%E2%80%90-Cadastrar-aluno), [UC002](https://github.com/personalnerd/hackathon-webalfa/wiki/UC002-%E2%80%90-Cadastrar-Professor-ou-Administrador)) e autenticado no sistema ([UC003](https://github.com/personalnerd/hackathon-webalfa/wiki/UC003-%E2%80%90-Acessar-o-sistema)).

## Caminho no sistema
- Página inicial > Acessar > Registro Individual

## Fluxo Principal
1. O usuário clica no botão "Excluir" na tabela de registros
2. O sistema exibe um alerta confirmando a exclusão e informando que os dados serão excluídos e não será possível a recuperação.
3. O usuário clica em "Ok".
4. A tela é atualizada, removendo o registro excluído da tabela de histórico do usuário.
5. Se o registro era único, a tela é atualizada exibindo a página vazia, sem histórico.

## Fluxo de exceção
1. O usuário clica no botão "Excluir" na tabela de registros
2. O sistema exibe um alerta confirmando a exclusão e informando que os dados serão excluídos e não será possível a recuperação.
3. O usuário clica em "Cancelar".
4. O alerta é fechado, o registro continua na tela, nada é afetado.

## Regras de Negócio
- Administradpores e professores podem excluir todos os registros de qualquer usuário.
- Alunos podem excluir os seus próprios registros.

## Telas
Alerta de exclusão:

![image](https://github.com/user-attachments/assets/d4e92d1f-caf2-4691-8567-58c54a61bb05)

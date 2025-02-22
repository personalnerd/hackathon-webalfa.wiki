## Descrição
Permite que professores e administradores visualizem o histórico dos alunos ou o aluno visualize seu próprio histórico.

## Perfis
- Administrador
- Professor
- Aluno

## Pré-Condições
- Usuário devidamente cadastrado ([UC001](https://github.com/personalnerd/hackathon-webalfa/wiki/UC001-%E2%80%90-Cadastrar-aluno), [UC002](https://github.com/personalnerd/hackathon-webalfa/wiki/UC002-%E2%80%90-Cadastrar-Professor-ou-Administrador)) e autenticado no sistema ([UC003](https://github.com/personalnerd/hackathon-webalfa/wiki/UC003-%E2%80%90-Acessar-o-sistema)).

## Caminho no sistema
- Página inicial > Acessar

## Fluxo Principal - Aluno
Ao acessar o sistema, o usuário do tipo Aluno já está na página "Registro Individual", com:
- o nome do aluno e nome de usuário
- o último registro e descrição do IMC
- tabela com o histórico de registros

## Fluxo Principal - Administrador ou Professor
1. Na página Dashboard, o usuário pesquisa pelo aluno na tabela de alunos
2. Clica no botão "Histórico do aluno"
3. O sistema exibe a página "Registro Individual" com:<br />
• o nome do aluno e nome de usuário<br />
• o último registro e descrição do IMC<br />
• tabela com o histórico de registros

## Fluxo de exceção - sem histórico
Se o aluno não tiver nenhum registro cadastrado, ao acessar a página "Registro Individual" é exibido o nome do aluno e uma mensagem de "nada por aqui" e uma indicação para cadastrar a primeira medição.

## Regras de Negócio
- É exibido em destaque o último IMC calculado e sua descrição (normal, sobrepeso, obesidade etc.)
- Na tabela são exibidos os demais registros como histórico

## Telas
Dashboard:

![image](https://github.com/user-attachments/assets/73dd06c2-a524-4c3b-a298-d7e91a69387e)

Registro Individual:

![image](https://github.com/user-attachments/assets/a0ba7647-866e-4a50-b834-4c6051085869)

Registro Individual vazio:

![image](https://github.com/user-attachments/assets/8c8a3948-72f0-4912-bad0-b5bb2fa0a644)

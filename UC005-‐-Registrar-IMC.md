## Descrição
Permite que usuários calculem o IMC e registrem no histórico.

## Perfis
- Administrador
- Professor
- Aluno

## Pré-Condições
- Usuário devidamente cadastrado ([UC001](https://github.com/personalnerd/hackathon-webalfa/wiki/UC001-%E2%80%90-Cadastrar-aluno), [UC002](https://github.com/personalnerd/hackathon-webalfa/wiki/UC002-%E2%80%90-Cadastrar-Professor-ou-Administrador)) e autenticado no sistema ([UC003](https://github.com/personalnerd/hackathon-webalfa/wiki/UC003-%E2%80%90-Acessar-o-sistema)).

## Caminho no sistema
- Página inicial > Acessar > Registro Individual > Novo registro > Modal "Cálculo de IMC"

## Fluxo Principal - Professor ou Administrador
1. O usuário preenche o peso (em quilogramas) e a altura (em metros).
2. Clica em "Calcular".
3. É exibido o cálculo do IMC e a descrição.
4. Clica no botão "Gravar".
5. O sistema exibe uma página com mensagem de sucesso e os botões "Volte para a lista" (volta para a lista de alunos) e "Ver cadastro do aluno" (volta para o histórico do aluno).

## Fluxo Principal - Aluno
1. O aluno preenche o peso (em quilogramas) e a altura (em metros).
2. Clica em "Calcular".
3. É exibido o cálculo do IMC e a descrição e o botão "Gravar" é habilitado.
4. Clica no botão "Gravar".
5. O sistema exibe uma página com mensagem de sucesso e o botão "Voltar".

## Fluxo de exceção 1
1. Usuário não preeenche nenhum campo ou não preenche todos os campos.
2. Clica em "Calcular".
3. É exibida uma mensagem de validação, solicitando o preenchimento correto dos campos peso e altura.
4. O botão "Gravar" continua desabilitado.

## Fluxo de exceção 2
1. Usuário preeenche os campos.
2. Clica em "Calcular".
3. É exibido o cálculo do IMC e a descrição e o botão "Gravar" é habilitado.
4. O usuário clica no botão X para fechar a modal.
5. A modal é fechada e o registro não é gravado.

## Regras de Negócio
- São permitidos o uso de ponto ou vírgula no preenchimento dos campos
- O campo "Aluno" já está preenchido automaticamente e não é permitido editar

## Telas
Modal de Cálculo de IMC:

![image](https://github.com/user-attachments/assets/e39ce14e-f4a1-4e63-a07c-872427dfc49c)

Validação dos campos:

![image](https://github.com/user-attachments/assets/860e2bb7-45f4-41a2-bcc0-a9e077c99c83)

Valores calculados:

![image](https://github.com/user-attachments/assets/f742ab7e-0cf4-43d0-a892-4ae13afd5eb6)

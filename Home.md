Projeto para o Hackathon de finalização da Pós-Graduação WebDev da [Faculdade Alfa Umuarama](https://www.alfaumuarama.edu.br/fau/).

## Problema a ser desenvolvido

Uma academia precisa de um programa para acompanhamento da evolução dos seus alunos quanto ao índice IMC. Portanto, resolveu-se contratar uma empresa para desenvolver uma aplicação onde o cliente ou aluno possa ser cadastrado, assim como o profissional ou professor que irá realizar as avaliações. Essas avaliações devem ser armazenadas, para saber se o aluno teve evolução ou não no IMC. O programa poderá gerar relatórios por aluno das últimas avaliações, se possível com gráficos. O sistema deve ser seguro, e acessado pelos professores, usuários administradores ou alunos.

## Linguagens, frameworks e banco de dados escolhidos
- [PHP](https://www.php.net/)
- HTML/CSS/[SASS](https://sass-lang.com/)
- [jQuery](https://jquery.com/)
- [Bootstrap](https://getbootstrap.com/)
- [Data Tables](https://datatables.net/)
- [MySQL](https://www.mysql.com/)

## Layout
Desenvolvimento responsivo com "mobile first", utilizando componentes personalizados do Bootstrap e tabelas criadas com a biblioteca Data Tables.

## Publicação
O sistema está publicado e funcionando no endereço [https://personalnerd.net.br/meuimc](https://personalnerd.net.br/meuimc)

Para testar o sistema:
- User: admin
- Senha: 4dm1n*

# Telas do Sistema
### Página Inicial
Logo, apresentação do sistema e botão de acessar.
O botão abre uma modal para login.

### Dashboard
Página inicial acessível pelos usuários administradores e professores.
Lista os alunos cadastrados.
Para cada aluno, um botão para visualizar o registro individual.
Acima o botão "Novo cadastro" abre uma modal para adicionar um novo cadastro (nome completo, nome de usuário, senha e tipo de cadastro)
Abaixo o botão "Área do Administrador".

### Registro Individual
Ao acessar o registro individual, exibe o histórico de registros de IMC e, em destaque, detalhes do último registro.
Acima o botão "Novo registro" e um ícone para excluir o cadastro do usuário.
Para cada registro, um botão para excluir.

#### Cálculo de IMC
Ao adicionar novo registro, um formulário para adicionar o peso e altura, um botão para calcular e outro para gravar.

### Área do Administrador
Um painel exibindo a quantidade de registros criados, categorizados por tipo, e a lista de usuários administradores e professores.
Acima o botão "Novo cadastro" abre uma modal para adicionar um novo cadastro.
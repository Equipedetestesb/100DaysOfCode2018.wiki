Saudações pessoal!

Como citei na última quarta, não realizei a publicação de nenhum post, pois estou conhecendo um pouco mais do mundo Git.
Ainda estou engatinhando no assunto, mas para não ficar com outra pendência esta semana, estarei citando nas próximas linhas, alguns comandos Git utilizados via linha de comando.

Após o Git instalado, é preciso configurá-lo com o nome de usuário, e-mail e o editor desejado.

Obs: Necessário utilizar um editor, podendo ser o CMD, Notepad++, Git Bash, VSCode, Eclipse, Vim, dentre outros.

Com o editor escolhido aberto, vamos lá....

**Configurando o usuário Git:**

`git config --global user.name "Seu Nome"`

Obs: Se der tudo certo o sistema não exibirá nada. Porém se der algum erro, o sistema exibirá a mensagem de erro.

**Configurando o email:**

`git config --global user.email "seunome@mail.com"`

**Configurando o editor principal do Git:**

`git config --global core.editor nomeEditor`

Obs: Se não definir o editor, será considerado o Vim como padrão.

***

**Consultando o usuário Git:**

`git config user.name`

**Consultando o email do usuário Git:**

`git config user.email`

**Consultando toda a configuração do meu Git:**

`git config --list`

***

**Inicializando o repositório onde serão guardados os arquivos do meu projeto:**

1º Criar uma pasta

`mkdir nomeDaPasta`

2º Acessar a pasta criada

`cd nomeDaPasta`

3º Inicializar um repositório git monitorado

(Obs: devo estar dento da pasta desejada)

`git init`

(Obs: Será criada uma pasta .git, oculta)

4º Verificar se o repositório foi inicializado

`cd .git`

5º Verificar o conteúdo da pasta .git

`dir`

Serão listados:

As pastas: branches (quais os branches do projeto); hooks (gatilhos para realização de certas ações); info; 
objects (objetos existentes); refs (referências existentes); 

Os arquivos: config (a configuração do repositório); description (descrição do repositório); HEAD  (qual é o branch padrão)

***

Dentro de um projeto Git, os **arquivos** possuem os seguintes **status**:

1. Untracked (Não marcado. Arquivo acabou de ser add no repositório mas ainda não é conhecido pelo Git);
2. Unmodified (Após ser add no Git. Mas não foi modificado);
3. Modified (Caso tenha sido modificado);
4. Staged (Arquivo pronto para ser commitado);

Obs: Após o commit, os arquivos são versionados e voltam a ser Unmodified.

Verificar os Status dos arquivos, bem como, saber como está o repositório, se há branches, se algo já foi commitado, se tem algo a commitar, etc

`git status`

**Entendendo a transição de status:**

1-Criar um arquivo

O status será Untracked.

2-Adicionar o arquivo

`git add NomeArquivo`

O status será Staged (pronto para ser commitado!)

3-Alterar o conteúdo do arquivo

O status será Modified

4-Commitar o arquivo

`git commit -m "Estou add o arquivo"`

obs: O "-m" significa será inserida uma mensagem/comentário.

***

**Gerenciamento de Commits**

Ver o Log (histórico), as informações sobre os commits realizados (hash, data, autors):

`git log`

Ver também o branch. Se houve merge, tags geradas, etc

`git log --decorate`

Ver todos os commits de um autor

`git log --author="NomeDoAutor"`

Ver, em ordem alfabética, quais são os autores, quantos e quais commits eles fizeram.

`git shortlog`

Ver, em ordem decrescente, a quantidade de commits de cada autor.

`git shortlog -sn`

Ver em forma gráfica o que está ocorrendo com os branches e versões dos arquivos.

`git log --graph`

Ver o que ocorreu no referido commit (o que foi adicionado, retirado, etc)

`git show InformarHash`

Ver as modificações realizadas no arquivo, antes mesmo de fazer o commit.

`git diff`

Ver somente o nome dos arquivos modificados
`git diff --name-only`

Por enquanto é isto!
Em breve novas informações e melhor organização do texto.
[05/09/2018 By Carlos Peçanha]

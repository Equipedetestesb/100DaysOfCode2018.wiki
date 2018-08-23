**[Em Elaboração. By Carlos Peçanha, 22/ago/2018]**

É interessante iniciarmos o projeto com a estruturação do ambiente de trabalho.
Diante disto, hoje (08/ago/2018) iniciei os estudos em Git, GitHub e compartilhamento do Projeto em Equipe. 

Primeira informação a saber:
**Git e GitHub são "coisas" diferentes!**

**Git** é uma ferramenta de controle de versão(vcs), de código aberto, com foco em velocidade e integridade de dados. Tem a mesma função de outras ferramentas como SourceSafe, SVN e TFS. 

**Github** é um site/serviço online, em atividade desde 2008, que permite que você hospede seus repositórios(projetos) usando o Git lá. Outras pessoas podem ver seus projetos, baixá-los, olhar o seu código. E você também pode ver o código dos outros, participar de projetos e seguir outros desenvolvedores. 
Pode-se considerá-lo como uma "rede social de programação"!

**No GitHub será possível:**

* Usar repositórios remotos;
* Acessar issue Traker (To Do list - lista de tarefas);
* Fazer Fork de um projeto (Fazer uma cópia ou bifurcar um projeto);
* Fazer Pull requests.

Para usar o **Git na linha de comando**, você precisará baixar, instalar e configurar o Git no seu computador.
Se você quer trabalhar com o Git localmente, mas não quer usar a linha de comando, você pode baixar e instalar o GitHub Desktop Client. 

**GitHub Desktop Client** é um cliente para desktop do GitHub. Ou seja, é um GitHub instalado no computador, de forma a possibilitar a criação e atuação em cópias dos projetos, porém offline. (todas as alterações serão refletidas automaticamente assim que você se reconectar à internet e sincronizar seus dados online)

**COMO INSTALAR O GITHUB DESKTOP:**

* Baixar e instalar o GitHub Desktop;
* Informar seu usuário e senha do gitHub;
* Informar seu nome e email (Para identificar os commits que você fez. Qualquer pessoa poderá ver essas informações);
* Colaborar com GitHub? (Opcional);
* Pronto! GitHub Desktop instalado localmente.

**COMO CONFIGURAR O GITHUB DESKTOP:**

* Abra o GitHub Desktop;
* Selecione um dos seus repositórios listados;
* Indique o local onde deverá ser colocada uma cópia do repositório selecionado acima;
* Será criada uma cópia do "<>code" do referido repositório.

(Achei o GitHub Desktop lento!)

**COMO USAR O GIT VIA LINHA DE COMANDO :**

1ª ETAPA: Criar uma conta GitHub
* Passo 1: Acessar o site https://github.com/
* Passo 2: Inscrever-se (Sign Up) no gitHub informando Username, email e password.
* Passo 3: Após realizar a inscrição, acessar https://github.com/ e realizar login (Sign in)

2ª ETAPA: Criar um repositório
* Passo 1: Clicar em "New repository"
* Passo 2: Informar o nome do repositório (Dica: Utilizar nomes curtos e fáceis de memorizar!)
* Passo 3: Informar uma descrição (opcional)
* Passo 4: Definir se o seu repositório será vísivel por qualquer pessoa porém somente pessoas autorizadas por você poderão fazer commits (Public) ou se só poderá ficar visível para pessoas autorizadas por você (Private)
* Passo 5: Marcar a opção de incializar o repositório com um arquivo README (opcional) (para saber mais, acesse http://pichiliani.com.br/como-fazer-um-bom-readme-para-o-seu-github/)
* Passo 6: Adicionar "gitignore" (para saber mais, acesse https://fjorgemota.com/gitignore-ou-como-ignorar-arquivos-no-git/)
* Passo 7: Adicionar uma licença (para saber mais, clicar no ícone de informação)
* Passo 8: Clicar em "Create repository"

Em Repositories você poderá verificar que seu repositório foi criado!

3ª ETAPA: Instalar o Git (Instalar a última versão)
* Passo 1: Baixar e instalar o Git através de https://git-scm.com/downloads

Ao clicar com o botão direito do mouse em uma pasta qualquer do seu computador, você poderá verificar a opção "Git Bash Here". Isto significa que o git foi instalado!

4ª ETAPA: Fazer uma cópia do repositório criado no GitHub, para o seu computador
* Passo 1: Criar uma pasta no seu computador onde quer colocar a cópia do repositório
* Passo 2: No GitHub, navegar até o repositório criado (ex.: Clicar em "Repositories" e depois no seu repositório)
* Passo 3: Clicar no botão verde "Clone or download"
* Passo 4: Na seção "Clonar com HTTPs", clicar no botão que fica ao lado do endereço URL do repositório, para poder copiá-lo
* Passo 5: Clicar com o botão direito do mouse na pasta criada no passo 1, e clicar em "Git Bash Here"
* Passo 6: No Git Bash, digitar "git clone" e colar o URL que você copiou no passo 4. Ele ficará assim, com seu nome de usuário do GitHub em vez de YOUR-USERNAME: $ clone git https://github.com/ SEU-USERNAME / <o nome do seu Repositorio.git>
* Passo 7: Pressionar Enter. Seu clone será criado!

Basta acessar a pasta que você criou no seu computador, no passo 1, e verificar que a cópia do repositório foi realizada.

**[EM ELABORAÇÃO]**




**COMO FAZER UM FORK DE UM REPOSITÓRIO:**

No gitHub navegar até o repositório desejado;
No canto superior direito da página, clicar em Fork.

**COMO MANTER O FORK SINCRONIZADO:**

-Configurar Git (configurar autenticação para o GitHub no git)
-Criar um clone local do fork
No momento, você tem um fork do repositório, mas não possui os arquivos nesse repositório em seu computador. Vamos criar um clone do seu fork localmente no seu computador.

No GitHub, navegue até o Fork do repositório escolhido.
Sob o nome do repositório, clique em Clonar ou fazer o download.
Botão Clonar URL Na seção Clonar com HTTPs, clique para copiar o URL clone para o repositório.

Bom!
Observei que precisaremos do seguinte: (Ainda estou confirmando os passos abaixo!)
* Cada um de nós deverá criar uma conta no GitHub
* Deveremos baixar e instalar o Git no nosso computador
* Deveremos baixar e instalar um Ambiente de Desenvolvimento (Eclipse, VSCode, etc)
* Deveremos linkar nossas máquinas com a conta GitHub do Projeto
* Deveremos incluir todos os membros do time no Projeto
* Devermos criar Issues (Tarefas) referentes ao Projeto [Cada um irá pegando as tarefas para atuar]
* Depois é só cada um realizar suas tarefas nas suas máquinas e reali8.zar os commits (envio do que fez para o GitHub)
* E cada um antes de iniciar algum trabalho no Projeto deverá realizar um push (atualizar a sua máquina com a última versão do projeto que está no GitHub)
* Tem outros conceitos tipo branch, fork, merge, etc

**Fontes: **
* HELP do www.github.com
* https://www.youtube.com/watch?v=yOrkq7VZKT8
* https://tableless.com.br/tudo-que-voce-queria-saber-sobre-git-e-github-mas-tinha-vergonha-de-perguntar/

**[Alteração by Carlos Peçanha, 15/ago/2018]**
**[Criação by Carlos Peçanha, 08/ago/2018]**

**Obs: Em breve vamos deslocar todos os arquivos de regras e explicações da Aba "Code" para a Aba "Wiki".**
**Pois tudo que for produzido nas respectivas máquinas pessoais e commitados para Projeto, cairá automaticamente na Aba "Code"**
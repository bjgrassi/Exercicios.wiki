##### Conferir se instalou o git na máquina 
`git --version`

##### Definir valores da configuração
`git config --global user.name "name"`

`git config --global user.email "email@email"`

##### Precisa de ajuda?
`git help <verb>`

`git <verb> --help`

EX: `git config --help`

##### Inicializar o git na pasta
`git init`

##### Antes de commitar, pode-se verificar as mudanças do projeto
`git status`

##### Adicionar arquivos na Staging Area
`git add -A`

##### Remover arquivos da Staging Area
`git reset`

##### Commitar
`git add -A`

`git commit -m "escreva aqui oq vc fez"`

`git status`

##### Ver os commits
`git log`

##### Clonar um repositório remoto para a máquina
`git clone <url>` <pasta desejada>

EX: `git clone ../oie .`

PS: o '.' significa a pasta que vc está

##### Ver informações sobre o repositório remoto e das branches
`git remote -v`

`git branch -a`

##### Verificar as mudanças feitas no código
`git giff`

##### Move as mudanças pro repositório remoto
`git push origin master`

PS: (Atenção ao pull)

##### Criar uma branch
`git branch <nome>`

##### Mudar para a branch
`git checkout <nome>`

##### Depois de commitar, mova as mudanças pro repositório remoto
`git push -u origin <nome>`

##### Faz o download das mudanças (commits) da branch remota, mas não os incorpora com a copia atual do repositório. O `git pull` = `git fetch` + `git merge` , pois o merge adiciona as mudanças.
`git fetch` 

##### Fazer merge dessa branch para o master
`git checkout master`

`git pull origin master`

`git branch --merged` //+ info

`git merge <nome>`

`git push origin master`

##### Verifica se já houve o merge. Se tiver só a master, não houve, se tiver as duas, houve merge
`git branch --merged`

##### Deletar a branch
`git branch -d <nome>` //deletou local

`git branch -a`

`git push origin --delete <nome>` //deleta no remoto

##### Mudar mensagem do último commit
`git commit --amend "nova msg"`

##### Mudar mensagem do último commit usando o [VIM](http://vim.wikia.com/wiki/Saving_a_file)
`git commit --amend`

##### Ver as mudanças feitas no commit (arquivos adicionados, ect)
`git log --stat`

##### Pega um commit de uma branch (não vai deletá-lo) e coloca na branch atual
`git cherry-pick <hash>` //basta os 6 primeiros valores

##### Os arquivos estarão *staged and ready to commit* (em verde); Pela GUI é *'staged files' area ready to commit*
`git reset --soft <hash>` //basta os 6 primeiros valores

//O commit vai sumir do log

##### Acesso no working directoy; os arquivos estarão *unstaged* (em vermelho) *and ready to be staged* (green) and then committed; Pela GUI é *'unstaged files' area ready to be moved to staged and then committed*
`git reset <hash>` //não precisa escrever mixed pq é default

##### Não visualizará os arquivos, pois foram todos deletados/como se nunca tivessem existido
`git reset --hard <hash>`

[ARTIGO COMANDO RESET](https://medium.com/@andgomes/os-tr%C3%AAs-tipos-de-reset-aa220658d9b2)

![IMAGEM PARA AJUDAR UM POUCO](https://i.stack.imgur.com/qRAte.jpg)

##### Remover tudo que não esteja no "staging index"; Continuação do último
`git clean -df`

##### Coleta commits na ordem que os referenciou
`git reflog`

##### Recupera até? commit desejado (precisa rodar o anterior)
`git checkout <hash>`

##### Desfaz mudanças no até o commit desejado (também adiciona um novo commit)
`git revert <hash>`

##### Salva mudanças da branch que você não quer manter no momento. É como se ficasse armazenado em um lugar escondido. Teste com `git diff` e `git status`
`git stash save "<msg>"`

##### Para aplicar essas mudanças na branch
`git stash list` //pegar o id

`git stash apply <stash_id>`

##### Apaga a mudança desejada
`git stash drop <stash_id>`

##### Apaga TUDO. Muito cuidado
`git stash clear`

##### Diffmerge é uma ferramenta que apresenta visualmente as mudanças da branch. Opção para caso não queira um GUI

##### Adiciona arquivos modificados e deletados. Não adiciona arquivos criados
`git add -u`

##### Adiciona todos os arquivos da pasta presente ~ acredito q seus filhos tbm~. O comando `git add -A` pegaria tbm as mudanças do pai (até o topo da árvore)
`git add .`

###### [Fonte: Corey Shafer](https://bit.ly/2JgQDXk)

##### Criar uma tag em seu repositório
`git tag -a nome_da_tag -m "mensagem"`

##### Listar todas as tags
`git tag`

###### [Para ver mais comandos](https://www.mdmstudio.com.br/technews/Entendendo-o-GIT---Uma-breve-introducao-ao-mundo-do-controle-de-versao.html)
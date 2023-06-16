# Curso Git em 3 Dias
## Autor: Andre Iacono
## Plataforma: Udemy
## Inicio: 15/06/2023
## Recurso: [git.zip](git.zip)

# Inicializando seu primeiro repositório
```
$ git init
```
* Ao inicialiar o repositorio os arquivos existentes passaram a ser controlado as suas versões.

# Status
## Untracked
* Arquivos que ainda não fazem parte do controle de versão.Se houver alguma alteração nos arquivos não vai tirar o snapshot, ou seja tirar copia desses arquivos.

```
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
        git.zip
        hamburger.jpg
        index.html
        tablesetting.jpg
        tablesetting2.jpg

```

## Tracked
* nesse caso ele tira o snapshot do arquivo modificado (commit) para criar uma nova versão.
* Pode ser feito por arquivo ou por todos os arquivos no diretorio.

### Por arquivo
```
$ git add index.html
git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   index.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
        git.zip
        hamburger.jpg
        tablesetting.jpg
        tablesetting2.jpg

```
* Nesse ponrto o arquivo index.html esta pronto para fazer o commit (snapshot) e caso queira retornar o arquivo para unstage basta usar o comando:m `git rm --cached <file>..`

```
$ git rm --cached index.html
rm 'index.html'
```
```
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
        git.zip
        hamburger.jpg
        index.html
        tablesetting.jpg
        tablesetting2.jpg

nothing added to commit but untracked files present (use "git add" to track)
```
### Todos no diretório

Pode usar dois comando `$ git add --all` ou `$ git add .` este ultimo o mais usado.

```
$ git add .
warning: in the working copy of 'index.html', LF will be replaced by CRLF the next time Git touches it
```

```
$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md
        new file:   git.zip
        new file:   hamburger.jpg
        new file:   index.html
        new file:   tablesetting.jpg
        new file:   tablesetting2.jpg

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md
```
* Nesse estágio todos os arquivos estão prontos para o commit

# Commit

Verifica todos os arquivos que estão no status staged e vai criar uma versão desses arquivos, vai tirar um ***snapshot***.

```
$ git commit -m "Primeiro commit - Todos arquivos inclusos"
[main (root-commit) 2fd06bc] Primeiro commit - Todos arquivos inclusos
 6 files changed, 195 insertions(+)
 create mode 100644 README.md
 create mode 100644 git.zip
 create mode 100644 hamburger.jpg
 create mode 100644 index.html
 create mode 100644 tablesetting.jpg
 create mode 100644 tablesetting2.jpg
```

```
$ git status
On branch main
nothing to commit, working tree clean
```
## Alterado documento e verificar a segunda versão.

```
$ git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")

```
## Verificar o que foi alterado
```
git diff
warning: in the working copy of 'index.html', LF will be replaced by CRLF the next time Git touches it
diff --git a/index.html b/index.html
index f0d55a0..8bd91cc 100644
--- a/index.html
+++ b/index.html
@@ -47,7 +47,7 @@ h1, h2, h3, h4, h5, h6 {

     <div class="w3-col m6 w3-padding-large">
       <h1 class="w3-center">About Catering</h1><br>
-      <h5 class="w3-center">Tradition since 1889</h5>
+      <h5 class="w3-center">Tradition since 1885</h5>
       <p class="w3-large">The Catering was founded in blabla by Mr. Smith in lorem ipsum dolor sit amet, consectetur adipiscing elit consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute iruredolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.We only use <span class="w3-tag w3-light-grey">seasonal</span> ingredients.</p>
       <p class="w3-large w3-text-grey w3-hide-medium">Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum consectetur adipiscing elit, sed do eiusmod temporincididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
     </div>
(END)
```
## Estagios arquivo

| Comando | Estagio |
|---------|---------|
|Está trabalhando inicialmente, alterado | Working |
|git add arquivo| Staging |
|git restore arquivo | descarta mudanças retorna working | 
|git commit | Commit|

```
$ git add index.html
warning: in the working copy of 'index.html', LF will be replaced by CRLF the next time Git touches it
```
```
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   index.html
```

```
$ git commit -m "Alterei a data fundação da empresa"
[main eca6054] Alterei a data fundação da empresa
 1 file changed, 1 insertion(+), 1 deletion(-)
```

# Git Log

Visualizar as alterações nas versões
```
$ git log
commit eca6054e0e777218e0c5bdfe4ff09fff998285e2 (HEAD -> main)
Author: Jairo Nascimento <jaironsousa@gmail.com>
Date:   Thu Jun 15 15:10:59 2023 -0300

    Alterei a data fundação da empresa

commit 237f9879f414a757874a8d1f064011f202f450eb
Author: Jairo Nascimento <jaironsousa@gmail.com>
Date:   Thu Jun 15 12:38:45 2023 -0300

    Alteração arquivo de readme

commit 2fd06bc2b61881a645212737a551c4cc8114098f
Author: Jairo Nascimento <jaironsousa@gmail.com>
Date:   Thu Jun 15 12:33:13 2023 -0300

    Primeiro commit - Todos arquivos inclusos
```

# Pulando Estagios

* Working para Commit

```
$ git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")

```

```
$ git commit -a -m "Alterei a data para 1880"
warning: in the working copy of 'index.html', LF will be replaced by CRLF the next time Git touches it
[main b323e9e] Alterei a data para 1880
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```
$ git status
On branch main
nothing to commit, working tree clean
```

# Removendo e restaurando arquivos

## comando `rm`
Remover arquivos do working e do índice

```
$ git rm hamburger.jpg
rm 'hamburger.jpg'
```

```
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        deleted:    hamburger.jpg

```
## Comando restore

* restaurando para staged
```
$ git restore --staged hamburger.jpg
```

```
$ git status
On branch main
Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        deleted:    hamburger.jpg
```
* Restaurando para working
```
$ git restore hamburger.jpg
```

```
$ git status
On branch main
nothing to commit, working tree clean
```

> Tem de executar os dois comandos quando os arquivos forem excluídos.

# Renomeando arquivos

## Comando mv

```
$ git mv hamburger.jpg hamburger2.jpg
```

```
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        renamed:    hamburger.jpg -> hamburger2.jpg
```
Retornando
```
$ git mv hamburger2.jpg hamburger.jpg
```

```
$ git status
On branch main
nothing to commit, working tree clean
```

# Realizando um Amend na mensagem

## Renomear mensagem de commit

```
$ git log
commit b323e9e445a99a0f4767883c26a5d09260e268f1 (HEAD -> main)
Author: Jairo Nascimento <jaironsousa@gmail.com>
Date:   Thu Jun 15 15:19:14 2023 -0300

    Alterei a data para 1880
```

```
$ git commit -m "Alterei a data de fundação da empresa 1880" --amend
[main ca17e80] Alterei a data de fundação da empresa 1880
 Date: Thu Jun 15 15:19:14 2023 -0300
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```
$ git log
commit ca17e80d0756933bb4337ba2f72bdde82279b904 (HEAD -> main)
Author: Jairo Nascimento <jaironsousa@gmail.com>
Date:   Thu Jun 15 15:19:14 2023 -0300

    Alterei a data de fundação da empresa 1880
```

# Log Detalhado

```
 git log -p
```

# Git Reset

É utilizado para retornar em linha no tempo
```
$ git log --oneline
ca17e80 (HEAD -> main) Alterei a data de fundação da empresa 1880
eca6054 Alterei a data fundação da empresa
237f987 Alteração arquivo de readme
2fd06bc Primeiro commit - Todos arquivos inclusos
```
## Tipo de Reset

| soft | mixed | hard |
|------|-------|------|

![gitreset](https://github.com/jairosousa/mywebsite-git/assets/8229570/0f4bd06c-c9ca-478c-aead-1a383b9cc6b3)

# Realizando o Reset Hard

```
$ git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")
```

```
$ git add .
warning: in the working copy of 'index.html', LF will be replaced by CRLF the next time Git touches it
```

```
$ git commit -m "Site atualizado"
[main 9cfd6a5] Site atualizado
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```
$ git log --oneline
9cfd6a5 (HEAD -> main) Site atualizado <<<------
ca17e80 Alterei a data de fundação da empresa 1880
eca6054 Alterei a data fundação da empresa
237f987 Alteração arquivo de readme
2fd06bc Primeiro commit - Todos arquivos inclusos
```

```
$ git reset --hard ca17e80
HEAD is now at ca17e80 Alterei a data de fundação da empresa 1880
```
> parametro --hard retorna e destroi a atual se for usado o `git reset` sem nenhum parametro o default é mixed.

```
$ git log --oneline
ca17e80 (HEAD -> main) Alterei a data de fundação da empresa 1880
eca6054 Alterei a data fundação da empresa
237f987 Alteração arquivo de readme
2fd06bc Primeiro commit - Todos arquivos inclusos
```
# Git alias (atalho)

Voçê pode criar atalhos para comando longos do git.

## Criar alias para o comando `git log --oneline`

```
git config --global alias.log1 "log --oneline"
```

```
$ git log1
ca17e80 (HEAD -> main) Alterei a data de fundação da empresa 1880
eca6054 Alterei a data fundação da empresa
237f987 Alteração arquivo de readme
2fd06bc Primeiro commit - Todos arquivos inclusos
```
## Local armazenamento do arquivo de configuração do git

`C:\Users\jnsou\.gitconfig`

# Branch

* Por default quando criamos o repositorio iniciamos com a branch principal no caso a main.

* Criação de novas brach é utilizada para quando for feitas alterações relevantes que modificara o projeto.
```
$ git branch
* main
```
![branch](https://github.com/jairosousa/mywebsite-git/assets/8229570/f1380d44-9b7d-4055-8137-34b7b691b86b)

# Criando a Branch

```
$ git branch AddMenu
```

```
$ git branch
  AddMenu
* main
```

## Acessar outra branch

```
/git (main)
$ git switch AddMenu
Switched to branch 'AddMenu'

/git (AddMenu)
$
```
```
$ git branch
* AddMenu
  main
```
```
$ git status
On branch AddMenu
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")
```

```
$ git add .
```

```
$ git commit -m "Adicionando o novo menu sales"
[AddMenu 5fd67e0] Adicionando o novo menu sales
 1 file changed, 1 insertion(+)
```

```
$ git log1
5fd67e0 (HEAD -> AddMenu) Adicionando o novo menu sales
ca17e80 (main) Alterei a data de fundação da empresa 1880
eca6054 Alterei a data fundação da empresa
237f987 Alteração arquivo de readme
2fd06bc Primeiro commit - Todos arquivos inclusos
```

```
$ git switch main
Switched to branch 'main'
```

```
$ git log1
ca17e80 (HEAD -> main) Alterei a data de fundação da empresa 1880
eca6054 Alterei a data fundação da empresa
237f987 Alteração arquivo de readme
2fd06bc Primeiro commit - Todos arquivos inclusos
```


```
$ git branch
  AddMenu
* main
```

## Realizar Merge na Main vindo da AddMenu

```
$ git merge -m "Merge da branch AddMenu para a branch Main" AddMenu
Updating ca17e80..5fd67e0
Fast-forward (no commit created; -m option ignored)
 index.html | 1 +
 1 file changed, 1 insertion(+)

```

```
$ git log1
5fd67e0 (HEAD -> main, AddMenu) Adicionando o novo menu sales
ca17e80 Alterei a data de fundação da empresa 1880
eca6054 Alterei a data fundação da empresa
237f987 Alteração arquivo de readme
2fd06bc Primeiro commit - Todos arquivos inclusos
```
# Removendo a Branch AddMenu

```
$ git branch -d AddMenu
Deleted branch AddMenu (was 5fd67e0).
```

```
$ git log1
5fd67e0 (HEAD -> main) Adicionando o novo menu sales
ca17e80 Alterei a data de fundação da empresa 1880
eca6054 Alterei a data fundação da empresa
237f987 Alteração arquivo de readme
2fd06bc Primeiro commit - Todos arquivos inclusos
```

```
$ git branch
* main
```
# GitHub

## Enviar um repositório existente a partir da linha de comando

```
git remote add origin https://github.com/jairosousa/mywebsite-git.git
git branch -M main
git push -u origin main
```

# Criar Nova Branch

```
$ git switch -c AddItem
Switched to a new branch 'AddItem'
```
## Realizar alteração no projeto
```


$ git status
On branch AddItem
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")

```
# Fazer commit
```
$ git add .
```

```
$ git commit -m "Adicionando o item Frittata ao menu"
[AddItem a29a11b] Adicionando o item Frittata ao menu
 1 file changed, 5 insertions(+), 1 deletion(-)
```

## Retornar para branch main
```
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
```
## Realizar o push para todas as branch's

```
$ git push --all
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 12 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 380 bytes | 380.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
remote:
remote: Create a pull request for 'AddItem' on GitHub by visiting:
remote:      https://github.com/jairosousa/mywebsite-git/pull/new/AddItem
remote:
To https://github.com/jairosousa/mywebsite-git.git
 * [new branch]      AddItem -> AddItem
```

## Merge local das branchs AddItem com a main

```
$ git merge -m "Merge das branchs AddItem na Main - Adicionando um item ao menu" AddItem
Updating 604facd..a29a11b
Fast-forward (no commit created; -m option ignored)
 index.html | 6 +++++-
 1 file changed, 5 insertions(+), 1 deletion(-)
```

```
$ git push --all
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/jairosousa/mywebsite-git.git
   604facd..a29a11b  main -> main
```

# Realizando o Pull das alterações

```
$ git branch -a
  AddItem
* main
  remotes/origin/AddItem
  remotes/origin/main
```

```
$ git pull
Updating a29a11b..9eda863
Fast-forward
 index.html | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```
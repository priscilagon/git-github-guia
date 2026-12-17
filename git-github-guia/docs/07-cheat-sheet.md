# 07 · Cheat sheet de comandos Git

Referência rápida organizada por tarefa. Baseada no *Git Cheat Sheet* de Julia Evans ([wizardzines.com](https://wizardzines.com)), com explicações em português.

## Começar

| Tarefa | Comando |
|---|---|
| Criar um repositório novo | `git init` |
| Clonar um repositório existente | `git clone <url>` |

## Preparar o commit

| Tarefa | Comando |
|---|---|
| Adicionar um arquivo (novo ou modificado) | `git add <file>` |
| Adicionar tudo | `git add .` |
| Escolher partes de um arquivo | `git add -p` |
| Mover / renomear arquivo | `git mv <old> <new>` |
| Apagar arquivo | `git rm <file>` |
| Esquecer um arquivo sem apagá-lo | `git rm --cached <file>` |
| Tirar um arquivo do staging | `git reset <file>` |
| Tirar tudo do staging | `git reset` |
| Ver o que foi adicionado | `git status` |

## Fazer commits

| Tarefa | Comando |
|---|---|
| Commit abrindo o editor de texto | `git commit` |
| Commit com mensagem | `git commit -m 'message'` |
| Commit de todas as alterações já rastreadas | `git commit -am 'message'` |

## Mover-se entre branches

| Tarefa | Comando |
|---|---|
| Trocar de branch | `git switch <name>` ou `git checkout <name>` |
| Criar uma branch | `git switch -c <name>` ou `git checkout -b <name>` |
| Listar branches | `git branch` |
| Listar pela mais recente | `git branch --sort=-committerdate` |
| Excluir uma branch | `git branch -d <name>` |
| Forçar a exclusão | `git branch -D <name>` |

## Comparar alterações (staged / unstaged)

| Tarefa | Comando |
|---|---|
| Tudo (staged e unstaged) | `git diff HEAD` |
| Só o que está staged | `git diff --staged` |
| Só o que não está staged | `git diff` |

## Comparar commits

| Tarefa | Comando |
|---|---|
| Diferença entre um commit e o pai dele | `git show <commit>` |
| Diferença entre dois commits | `git diff <commit> <commit>` |
| Um arquivo desde um commit | `git diff <commit> <file>` |
| Resumo da diferença | `git diff <commit> --stat` · `git show <commit> --stat` |

## Formas de se referir a um commit

Sempre que um comando pede `<commit>`, vale qualquer uma destas:

| Forma | Exemplo |
|---|---|
| uma branch | `main` |
| uma tag | `v0.1` |
| um ID de commit | `3e887ab` |
| uma branch remota | `origin/main` |
| o commit atual | `HEAD` |
| 3 commits atrás | `HEAD^^^` ou `HEAD~3` |

## Descartar alterações

| Tarefa | Comando |
|---|---|
| Descartar alterações não staged de um arquivo | `git restore <file>` ou `git checkout <file>` |
| Descartar staged e unstaged de um arquivo | `git restore --staged --worktree <file>` ou `git checkout HEAD <file>` |
| Descartar tudo, staged e unstaged | `git reset --hard` |
| Apagar arquivos não rastreados | `git clean` |
| Guardar tudo temporariamente (stash) | `git stash` |

> `git reset --hard` e `git clean` não têm volta. Confira com `git status` antes.

## Editar o histórico

| Tarefa | Comando |
|---|---|
| "Desfazer" o último commit, mantendo os arquivos | `git reset HEAD^` |
| Juntar os últimos 5 commits em um | `git rebase -i HEAD~5` (troque `pick` por `fixup` nos que devem ser unidos ao anterior) |
| Recuperar após um rebase que deu errado | `git reflog BRANCHNAME`, ache o commit certo e rode `git reset --hard <commit>` |
| Mudar a mensagem do último commit (ou incluir arquivo esquecido) | `git commit --amend` |

## Arqueologia de código

| Tarefa | Comando |
|---|---|
| Histórico de uma branch | `git log main` · `git log --graph main` · `git log --oneline` |
| Commits que alteraram um arquivo | `git log <file>` |
| Idem, incluindo antes de renomear | `git log --follow <file>` |
| Commits que adicionaram/removeram um texto | `git log -G banana` |
| Quem alterou cada linha por último | `git blame <file>` |

## Combinar branches divergentes

| Estratégia | Comandos |
|---|---|
| Rebase | `git switch banana` → `git rebase main` |
| Merge | `git switch main` → `git merge banana` |
| Squash merge | `git switch main` → `git merge --squash banana` → `git commit` |
| Fast-forward (atualizar uma branch com outra) | `git switch main` → `git merge banana` |
| Copiar um commit para a branch atual | `git cherry-pick <commit>` |

Diagramas de cada uma no [capítulo 04](04-branches.md).

## Restaurar um arquivo antigo

```bash
git checkout <commit> <file>
# ou
git restore <file> --source <commit>
```

## Remoto e push

| Tarefa | Comando |
|---|---|
| Adicionar um remoto | `git remote add <name> <url>` |
| Enviar a `main` para o `origin` | `git push origin main` |
| Enviar a branch atual | `git push` |
| Enviar uma branch pela primeira vez | `git push -u origin <name>` |
| Push forçado (mais seguro) | `git push --force-with-lease` |
| Enviar tags | `git push --tags` |

## Receber alterações

| Tarefa | Comando |
|---|---|
| Baixar sem alterar suas branches | `git fetch origin main` |
| Baixar e fazer rebase | `git pull --rebase` |
| Baixar e fazer merge | `git pull origin main` ou `git pull` |

## Configurar o Git

| Tarefa | Comando |
|---|---|
| Definir uma opção | `git config user.name 'Your Name'` |
| Definir para todos os repositórios | `git config --global ...` |
| Criar um alias | `git config alias.st status` |
| Ver todas as opções | `man git-config` |

## Arquivos importantes

| Arquivo | Função |
|---|---|
| `.git/config` | configuração local do repositório |
| `~/.gitconfig` | configuração global do usuário |
| `.gitignore` | lista de arquivos a ignorar |

---

⬅️ [06 · Trabalho em equipe](06-trabalho-em-equipe.md) · ➡️ [08 · Boas práticas e glossário](08-boas-praticas-glossario.md)

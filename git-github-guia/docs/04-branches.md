# 04 · Branches (ramificações)

Uma **branch** é uma linha independente de desenvolvimento. A principal costuma se chamar `main`. Alterações feitas numa branch não afetam as outras até serem mescladas.

**Por que usar:** isolamento de funcionalidades, trabalho paralelo, experimentação sem risco, revisão antes de integrar e reversão simples (basta descartar a branch).

## Criar, listar e trocar

```bash
git branch                      # lista as branches locais
git branch --sort=-committerdate  # ordena pela mais recente

git switch <nome>               # trocar de branch
git checkout <nome>             # forma equivalente (mais antiga)

git switch -c <nome>            # criar e já trocar
git checkout -b <nome>          # forma equivalente
```

## Excluir

```bash
git branch -d <nome>            # exclui se já foi mesclada
git branch -D <nome>            # força a exclusão (perde trabalho não mesclado)
git push origin --delete <nome> # exclui também no GitHub
```

## Combinar branches que divergiram

Nos exemplos, a branch `banana` criou os commits **D** e **E** a partir do commit **C** da `main`.

```text
Antes:   A ── B ── C            main
                    \
                     D ── E     banana
```

### Merge: preserva o histórico

```bash
git switch main
git merge banana
```

Cria um commit de mesclagem com dois pais. O histórico das duas branches fica intacto.

```text
Depois:  A ── B ── C ──────── M   main
                    \        /
                     D ──── E     banana
```

### Rebase: histórico linear

```bash
git switch banana
git rebase main
```

Reaplica D e E por cima da `main`. Os commits originais são substituídos por cópias (D′ e E′).

```text
Depois:  A ── B ── C ── D′ ── E′   banana (main continua em C)
```

> Não faça rebase de commits que já foram enviados e que outras pessoas usam.

### Squash merge: tudo em um commit

```bash
git switch main
git merge --squash banana
git commit
```

```text
Depois:  A ── B ── C ── DE   main
```

### Fast-forward: quando não há divergência

Se a `main` não recebeu nada novo, ela apenas avança até a `banana`. Nenhum commit é criado.

```bash
git switch main
git merge banana
```

```text
Antes:   A ── B ── C ── D ── E
                   main      banana
Depois:  A ── B ── C ── D ── E
                             main, banana
```

### Cherry-pick: copiar um único commit

```bash
git cherry-pick <commit>
```

Aplica na branch atual uma cópia de um commit específico de outra branch.

## Conflitos de merge

Acontecem quando duas branches alteram a mesma linha. O Git marca o trecho no arquivo:

```text
<<<<<<< HEAD
versão da branch atual
=======
versão da outra branch
>>>>>>> nome-da-branch
```

Para resolver:

1. edite o arquivo e escolha o que fica (apague as marcações `<<<<<<<`, `=======`, `>>>>>>>`);
2. `git add <arquivo>`;
3. `git commit` para concluir o merge.

Conversar com a equipe sobre quem mexe em quê reduz conflitos.

---

⬅️ [03 · Comandos básicos](03-comandos-basicos.md) · ➡️ [05 · GitHub e repositório remoto](05-github-remoto.md)

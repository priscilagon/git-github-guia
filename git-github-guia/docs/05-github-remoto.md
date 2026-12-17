# 05 · GitHub e repositório remoto

## Criar conta e repositório

1. Acesse <https://github.com> e clique em **Sign up**.
2. Informe e-mail, senha e um nome de usuário; confirme o e-mail. O plano **Free** basta.
3. Para criar um repositório, use o botão **+ → New repository**.
4. Defina um nome curto, sem espaços, e escolha a visibilidade:

| Público | Privado |
|---|---|
| Qualquer pessoa vê o código | Só colaboradores convidados |
| Bom para portfólio e código aberto | Bom para projetos internos ou acadêmicos |

5. Marque **Add a README file** para já iniciar com um arquivo de descrição.

## Conectar o Git local ao GitHub

Dois caminhos:

- **Clonar** um repositório que já existe: `git clone git@github.com:usuario/projeto.git`;
- **Adicionar um remoto** a um repositório local:

```bash
git remote add origin git@github.com:usuario/projeto.git
git remote -v        # confere os remotos
```

`origin` é o apelido padrão do repositório remoto. O `git clone` já o cria sozinho.

Prefira a URL **SSH** (configurada no [capítulo 02](02-instalacao-configuracao.md)); a URL HTTPS pede usuário e token.

## Enviar alterações (`git push`)

```bash
git push origin main            # envia a main para o origin
git push                        # envia a branch atual para a branch remota vinculada
git push -u origin <nome>       # primeira vez: envia e cria o vínculo (tracking)
git push --tags                 # envia as tags
git push --force-with-lease     # push forçado, mas falha se alguém enviou algo novo
```

> Evite `git push --force`. O `--force-with-lease` é a versão mais segura.

## Receber alterações

```bash
git fetch origin main          # baixa as novidades sem mexer nas suas branches
git fetch --all --prune        # atualiza todas as branches remotas e remove referências apagadas

git pull origin main           # fetch + merge na branch atual
git pull                       # idem, para a branch vinculada
git pull --rebase              # fetch + rebase
```

## Como saber o que mudou antes de enviar

```bash
git diff                 # alterações ainda não staged
git diff --staged        # alterações staged
git diff HEAD            # tudo, em relação ao último commit
```

---

⬅️ [04 · Branches](04-branches.md) · ➡️ [06 · Trabalho em equipe](06-trabalho-em-equipe.md)

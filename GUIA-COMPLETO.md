# Git e GitHub: guia completo

> Versão em arquivo único. Curso Técnico em Desenvolvimento de Sistemas, professora Priscila Gonçalves.


---

# 01 · Conceitos: Controle de Versão, Git e GitHub

## O que é controle de versão?

Sistema que registra as alterações feitas em arquivos ao longo do tempo. Permite voltar a versões anteriores, saber quem alterou o quê e quando, e trabalhar em equipe sem sobrescrever o trabalho dos outros.

**Sem controle de versão:**

- arquivos como `projeto_final_v2_definitivo.zip`;
- dificuldade em saber qual é a versão mais recente;
- perda de código ao sobrescrever o trabalho de um colega;
- impossibilidade de reverter uma alteração que quebrou o sistema.

## Centralizado x distribuído

| Centralizado (ex.: SVN) | Distribuído (ex.: Git) |
|---|---|
| Um único repositório no servidor | Cada máquina tem uma cópia completa do histórico |
| Depende de conexão com o servidor | Funciona offline e sincroniza depois |
| Falha no servidor pode perder o histórico | O projeto existe em várias cópias |

## O que é o Git?

Sistema de controle de versão **distribuído**, criado por Linus Torvalds em 2005.

- funciona localmente, no seu computador;
- rápido, leve e eficiente;
- permite trabalhar offline;
- cria um histórico completo do projeto.

## O que é o GitHub?

Plataforma em nuvem que **hospeda repositórios Git** e facilita a colaboração.

- armazena repositórios online;
- facilita o trabalho em equipe;
- permite revisão de código (Pull Requests);
- oferece gestão de projetos (Issues, Projects, Actions).

## Git x GitHub

| Git | GitHub |
|---|---|
| Ferramenta instalada na máquina | Serviço web que hospeda repositórios |
| Versionamento local | Sincronização e colaboração na nuvem |
| Funciona sem internet | Adiciona Pull Requests, Issues e Actions |
| — | Alternativas: GitLab, Bitbucket |

## Como funciona (fluxo básico)

1. **Trabalhe localmente**: edite arquivos no seu projeto.
2. **Salve com Git**: registre as mudanças (commits).
3. **Envie para o GitHub**: `push` para o repositório remoto.
4. **Colabore**: outros baixam (`pull`), revisam e contribuem.

Atualize seu projeto (`pull`) sempre com as mudanças da equipe.

## Estrutura de operação do Git

```text
LOCAL (seu computador)                                   REMOTO (GitHub)
┌───────────────────┐ git add ┌──────────────┐ git commit ┌────────────────────┐ git push ┌──────────────────┐
│ 1. Working        │ ──────▶ │ 2. Staging   │ ─────────▶ │ 3. Repositório     │ ───────▶ │ 4. Repositório   │
│    Directory      │         │    Area      │            │    local (.git)    │ ◀─────── │    remoto        │
└───────────────────┘         └──────────────┘            └────────────────────┘ git pull └──────────────────┘
```

| Área | O que é |
|---|---|
| **Working Directory** | Onde você cria e edita os arquivos do projeto |
| **Staging Area** | Área intermediária onde as mudanças são organizadas antes do commit |
| **Repositório local (.git)** | Histórico de commits, branches, tags e metadados |
| **Repositório remoto** | GitHub/GitLab/Bitbucket: backup, colaboração, integração e deploy |

### Estado dos arquivos

- **Não rastreado (untracked)**: arquivo novo, desconhecido pelo Git;
- **Modificado (modified)**: alterado, mas fora do staging;
- **Rastreado / staged (tracked)**: adicionado com `git add`, pronto para o commit.

## Benefícios

- **Segurança**: histórico completo e backup na nuvem.
- **Colaboração**: várias pessoas trabalhando juntas.
- **Qualidade**: revisão de código e boas práticas.
- **Rastreabilidade**: saiba quem, quando e por que as mudanças foram feitas.
- **Produtividade**: automações e integrações (CI/CD com GitHub Actions).

> **Em resumo:** o Git cuida do controle de versão no seu computador. O GitHub leva seu código para a nuvem e conecta sua equipe.


---

# 02 · Instalação e configuração

## Instalando o Git

| Sistema | Como instalar |
|---|---|
| **Windows** | Baixe o instalador em <https://git-scm.com> e siga o assistente com as opções padrão. Ele instala também o **Git Bash**. |
| **Linux (Debian/Ubuntu)** | `sudo apt update && sudo apt install git` |
| **macOS** | `brew install git` (Homebrew) ou o instalador oficial |

Confirme a instalação:

```bash
git --version
```

> No Windows, os comandos deste guia são digitados no **Git Bash**. No Linux e no macOS, use o terminal padrão.

## Identificação no Git

Configure uma única vez por máquina. Use o **mesmo e-mail cadastrado no GitHub**.

```bash
# Nome de usuário (global)
git config --global user.name "Seu nome"

# E-mail (global)
git config --global user.email "Seu email de cadastro do GitHub"

# Listar as configurações atuais
git config --list
```

## Chave SSH

A chave SSH permite que o Git se autentique no GitHub sem pedir senha a cada operação.

### 1. Gerar uma nova chave

1. Abra o **Git Bash**.
2. Execute, trocando o e-mail pelo do seu GitHub:

   ```bash
   ssh-keygen -t ed25519 -C "seu_email@exemplo.com"
   ```

   Se o sistema for antigo e não suportar Ed25519:

   ```bash
   ssh-keygen -t rsa -b 4096 -C "seu_email@exemplo.com"
   ```

3. No Windows, abra a pasta `.ssh` dentro da pasta do seu usuário.
4. Localize o arquivo **`.pub`** (chave pública) e abra-o no Bloco de Notas.
5. Selecione tudo (`Ctrl + A`) e copie (`Ctrl + C`).

> Nunca compartilhe o arquivo **sem** a extensão `.pub`: ele é a sua chave privada.

### 2. Adicionar a chave à conta do GitHub

1. No canto superior direito de qualquer página, clique na sua **foto de perfil** e em **Settings**.
2. Na barra lateral esquerda, clique em **SSH and GPG keys**.
3. Clique em **New SSH key**.
4. Em **Title**, dê um nome descritivo (ex.: "Laptop pessoal").
5. Selecione o tipo de chave: **autenticação** ou **assinatura** (a assinatura serve para verificação de commits).
6. Cole a chave no campo **Key** e salve.

### 3. Testar a conexão

```bash
ssh -T git@github.com
```

Na primeira vez pode aparecer um aviso perguntando se você confia no host. Digite `yes`. A resposta esperada é parecida com:

```text
Hi usuario! You've successfully authenticated, but GitHub does not provide shell access.
```


---

# 03 · Comandos básicos: do zero ao primeiro commit

## Ciclo dos arquivos

```text
Não rastreado ──git add──▶ Staged ──git commit──▶ Commitado
      ▲                      │
      └──── Modificado ◀─────┘  (alterou de novo depois do commit)
```

## Criar um repositório (`git init`)

Dentro da pasta do projeto:

```bash
cd meu-projeto
git init
```

Cria a pasta oculta **`.git`**, que guarda todo o histórico. Nunca a edite ou apague: sem ela, o histórico local se perde.

## Clonar um repositório existente

```bash
git clone <url>
# exemplo
git clone git@github.com:usuario/meu-projeto.git
```

## Ver o estado (`git status`)

```bash
git status
```

Mostra o que está staged, o que foi modificado e o que não está rastreado. Use com frequência.

## Preparar alterações (`git add`)

```bash
git add <arquivo>     # um arquivo
git add .             # tudo (novos e modificados)
git add -p            # escolher trechos de um arquivo, interativamente
```

## Mover, renomear e remover arquivos

```bash
git mv <antigo> <novo>        # mover / renomear
git rm <arquivo>              # apagar o arquivo
git rm --cached <arquivo>     # parar de rastrear, sem apagar do disco
```

## Tirar do staging

```bash
git reset <arquivo>    # um arquivo
git reset              # tudo
```

## Registrar (`git commit`)

```bash
git commit                       # abre o editor para escrever a mensagem
git commit -m "mensagem"         # mensagem direta
git commit -am "mensagem"        # inclui tudo que já é rastreado (não pega arquivos novos)
```

### Boas mensagens de commit

- curtas, claras e no imperativo ("Adiciona", "Corrige");
- digam **o que** foi feito, não como o código funciona;
- vários commits pequenos em vez de um gigante;
- evite "ajustes" e "correções diversas";
- relacione o commit a uma tarefa específica.

Exemplo: `git commit -m "Implementa cadastro de produto"`

## Consultar o histórico (`git log`)

```bash
git log                  # completo
git log --oneline        # uma linha por commit
git log --graph main     # com o grafo de branches
```

## Ignorar arquivos (`.gitignore`)

Crie um arquivo `.gitignore` na raiz do projeto:

```gitignore
node_modules/
*.log
.env
target/
```

> Arquivos que **já estavam rastreados** continuam versionados mesmo depois de entrarem no `.gitignore`. Para removê-los do rastreamento: `git rm --cached <arquivo>`.


---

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

# 06 · Trabalho em equipe com Git e GitHub

Em uma equipe, cada colaborador trabalha numa cópia local do mesmo repositório e **evita alterar diretamente a `main`**. O fluxo mais seguro combina **branches + commits + Pull Requests**.

## Organização dos projetos e grupos no GitHub

```text
Usuário GitHub do professor (csilvasobrinho)
        │
        ▼
Organização GitHub: CETAM
 ├── Repositórios                    ├── Teams (permissões)
 │    • Projeto01_Grupo01            │    • Grupo01 … Grupo06 (writing / escrita)
 │    • Projeto01_Grupo03            │    • Professores (admin)
 │    • Projeto01_Grupo05
 │    • Projeto02_Grupo02
 │    • Projeto02_Grupo04
 │    • Projeto02_Grupo06
```

- a **organização** agrupa todos os repositórios da turma;
- cada **repositório** pertence a um projeto e a um grupo;
- cada **team** recebe permissão de escrita no repositório do seu grupo;
- o team **Professores** tem permissão de administrador.

## Passo a passo do fluxo

### 1. O projeto fica em um repositório

Exemplo: `github.com/cetam/sistema-escola`. O responsável (o professor) adiciona os colaboradores e dá a cada um a permissão de trabalho.

### 2. Cada colaborador clona o projeto

```bash
git clone https://github.com/cetam/sistema-escola.git
```

João, Maria e Carlos fazem o mesmo e passam a ter cada um a sua cópia local.

### 3. Ninguém trabalha direto na `main`

Cada pessoa cria uma branch para a sua tarefa:

```bash
git checkout -b feature/cadastro-alunos        # João
git checkout -b feature/cadastro-professores   # Maria
git checkout -b feature/controle-financeiro    # Carlos
```

### 4. Cada colaborador trabalha na sua branch

João cria seus arquivos (por exemplo `Aluno.java`, `AlunoController.java`, `AlunoService.java`, `AlunoRepository.java` e `aluno.html`) e então:

```bash
git status
git add .
git commit -m "Implementa cadastro de alunos"
git push origin feature/cadastro-alunos
```

A branch de João agora está no GitHub.

### 5. Abrir um Pull Request

No GitHub, João solicita que a branch dele seja incorporada à `main`. Isso é um **Pull Request (PR)**: permite que outros analisem o código **antes** de ele entrar na `main`.

### 6. Revisão de código

Maria comenta, por exemplo: *"Seria melhor validar o CPF antes de salvar."*

João corrige na mesma branch:

```bash
git add .
git commit -m "Adiciona validação de CPF"
git push
```

O **mesmo Pull Request é atualizado automaticamente**.

### 7. Antes de começar um novo trabalho

Atualize a `main`. É um passo muito importante: ele baixa o que os outros já integraram.

```bash
git checkout main
git pull origin main
git checkout -b feature/matriculas
```

### 8. Ciclo do colaborador

```bash
git clone URL
git checkout main
git pull origin main
git checkout -b feature/cadastro-aluno

# desenvolver

git status
git add .
git commit -m "Implementa cadastro de aluno"
git push -u origin feature/cadastro-aluno
```

### 9. Depois do push

```text
GitHub → Pull Request → Code Review → Aprovação → Merge → main
                                      └──── responsabilidade do professor ────┘
```

## Roteiro oficial da disciplina: três momentos

*Guia do Prof. Cleverson S. Sobrinho (CETAM, Projeto de Sistemas Computacionais Web).*

### Momento 01: antes de iniciar qualquer trabalho

```bash
# 1. Verificar em qual branch você está
git branch

# 2. Verificar se existem alterações locais
git status

# 3. Atualizar as referências de todas as branches remotas
git fetch --all --prune

# 4. Atualizar a branch principal local
git switch main
git pull origin main

# 5. Criar/entrar na sua branch de trabalho
git switch nome-da-sua-branch
```

Se a branch de trabalho **já existe no remoto**, sincronize-a:

```bash
git switch nome-da-sua-branch
git pull origin nome-da-sua-branch
```

Se você **vai criar** a branch para uma nova tarefa:

```bash
git switch main
git pull origin main

git switch -c minha-feature
```

### Momento 02: fluxo depois da sincronização

```bash
# trabalhar no código
git status
git add .
git commit -m "Implementa cadastro de produto"
git push origin minha-branch
```

Se a branch ainda não tem vínculo com a branch remota:

```bash
git push -u origin nome-da-sua-branch
```

### Momento 03: no GitHub

| Quem | O que faz |
|---|---|
| **Aluno** | Localiza a sua branch; abre o **Pull Request → `main`**; aguarda a aprovação |
| **Professor** | Realiza o **merge** |

## Resumo visual

```text
 clone ─▶ main atualizada ─▶ branch própria ─▶ commits ─▶ push ─▶ Pull Request
                                                                       │
              nova tarefa ◀── pull da main ◀── merge pelo professor ◀──┘
```


---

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

# 08 · Boas práticas e glossário

## Boas práticas

- **Commits pequenos** e com mensagens claras.
- **Uma branch por tarefa**; nunca trabalhe direto na `main`.
- **Pull Request sempre**, com revisão antes do merge.
- **`git pull` antes de começar** para evitar divergências grandes.
- **Use `.gitignore`** para não versionar dependências, builds e segredos (`.env`).
- **Converse com a equipe** sobre quem altera o quê.
- **Confira `git status`** antes de `add`, `commit` e de qualquer comando destrutivo.

## Erros comuns

| Erro | Como evitar |
|---|---|
| Trabalhar direto na `main` | Crie uma branch para cada tarefa |
| Esquecer o `git pull` antes de começar | Siga o Momento 01 do [capítulo 06](06-trabalho-em-equipe.md) |
| Commits gigantes e genéricos | Commite a cada etapa concluída, com mensagem específica |
| Subir `node_modules/`, `.env` etc. | Configure o `.gitignore` desde o início |
| Merge sem revisão | Passe sempre por Pull Request |
| `git reset --hard` sem conferir | Rode `git status` e `git stash` antes se tiver dúvida |

## Glossário

| Termo | Significado |
|---|---|
| **Repositório** | Pasta de projeto acompanhada pelo Git (com a pasta `.git`) |
| **Commit** | "Fotografia" do projeto, com autor, data e mensagem |
| **Branch** | Linha independente de desenvolvimento |
| **main** | Branch principal do projeto |
| **HEAD** | O commit em que você está agora |
| **Staging area** | Área onde as mudanças esperam para entrar no próximo commit |
| **Remoto (remote)** | Versão do repositório hospedada em outro lugar, como o GitHub |
| **origin** | Apelido padrão do repositório remoto |
| **Clone** | Cópia local completa de um repositório remoto |
| **Push** | Enviar commits locais ao remoto |
| **Pull** | Baixar mudanças do remoto e integrá-las (fetch + merge/rebase) |
| **Fetch** | Baixar mudanças do remoto sem integrá-las |
| **Merge** | Unir o histórico de duas branches |
| **Rebase** | Reaplicar commits sobre outra base, deixando o histórico linear |
| **Pull Request (PR)** | Pedido para incorporar uma branch à `main`, com revisão |
| **Code review** | Análise do código por outra pessoa antes do merge |
| **Conflito** | Duas alterações na mesma parte do arquivo que o Git não sabe unir sozinho |
| **Stash** | Pilha onde se guardam alterações temporariamente |
| **Tag** | Marca nomeada em um commit, usada para versões (`v0.1`) |
| **SSH** | Forma de autenticar no GitHub com par de chaves |
| **Organização** | Conta do GitHub que agrupa repositórios e equipes |
| **Team** | Grupo de pessoas com permissões em repositórios da organização |

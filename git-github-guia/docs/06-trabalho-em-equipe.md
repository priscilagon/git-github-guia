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

⬅️ [05 · GitHub e repositório remoto](05-github-remoto.md) · ➡️ [07 · Cheat sheet](07-cheat-sheet.md)

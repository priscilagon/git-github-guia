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

⬅️ [Voltar ao índice](../README.md) · ➡️ [02 · Instalação e configuração](02-instalacao-configuracao.md)

# Git e GitHub: manual básico de utilização

Material de apoio do **Curso Técnico em Desenvolvimento de Sistemas**, com a professora **Priscila Gonçalves**.
Reúne, em um só lugar, tudo o que o aluno precisa para versionar um projeto do zero, usando comandos Git e o GitHub, individualmente e em equipe.

## Índice

| # | Capítulo | O que você aprende |
|---|---|---|
| 01 | [Conceitos](docs/01-conceitos.md) | Controle de versão, Git x GitHub, áreas do Git |
| 02 | [Instalação e configuração](docs/02-instalacao-configuracao.md) | Instalar o Git, identificar-se, criar e testar a chave SSH |
| 03 | [Comandos básicos](docs/03-comandos-basicos.md) | `init`, `status`, `add`, `commit`, `log`, `.gitignore` |
| 04 | [Branches](docs/04-branches.md) | Criar, trocar, mesclar (merge, rebase, squash), conflitos |
| 05 | [GitHub e repositório remoto](docs/05-github-remoto.md) | Conta, repositório, `clone`, `push`, `fetch`, `pull` |
| 06 | [Trabalho em equipe](docs/06-trabalho-em-equipe.md) | Organização CETAM, fluxo com branches e Pull Requests, roteiro em 3 momentos |
| 07 | [Cheat sheet](docs/07-cheat-sheet.md) | Todos os comandos por tarefa, para consulta rápida |
| 08 | [Boas práticas e glossário](docs/08-boas-praticas-glossario.md) | Erros comuns e termos importantes |

> Prefere um único arquivo? Veja o [GUIA-COMPLETO.md](GUIA-COMPLETO.md).

## Por onde começar

1. Leia o [capítulo 01](docs/01-conceitos.md) para entender a ideia.
2. Siga o [capítulo 02](docs/02-instalacao-configuracao.md) para preparar a máquina.
3. Pratique os capítulos 03 a 05 num repositório de teste.
4. Antes de trabalhar em grupo, estude o [capítulo 06](docs/06-trabalho-em-equipe.md).
5. Mantenha o [cheat sheet](docs/07-cheat-sheet.md) à mão.

## Resumo do fluxo em equipe

```bash
git switch main
git pull origin main              # 1. atualizar a main
git switch -c feature/minha-tarefa # 2. criar sua branch

# 3. trabalhar...
git status
git add .
git commit -m "Implementa minha tarefa"
git push -u origin feature/minha-tarefa   # 4. enviar

# 5. No GitHub: abrir Pull Request → main e aguardar aprovação.
#    O professor faz o merge.
```

## Fontes

Este repositório une e reorganiza o conteúdo de três materiais:

- *Guia Prático para Utilização de Git/GitHub com Repositórios em Equipe*, Prof. Cleverson S. Sobrinho (CETAM, Projeto de Sistemas Computacionais Web), rev. 00.
- *Organização de Projetos* (apresentação, GitHub), CETAM.
- *Git Cheat Sheet*, Julia Evans ([wizardzines.com](https://wizardzines.com)).

Os comandos do cheat sheet foram reescritos e explicados em português. Os direitos dos materiais originais pertencem aos seus autores.

## Autoria da compilação

Curso Técnico em Desenvolvimento de Sistemas, professora Priscila Gonçalves.

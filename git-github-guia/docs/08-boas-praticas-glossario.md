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

---

⬅️ [07 · Cheat sheet](07-cheat-sheet.md) · 🏠 [Voltar ao índice](../README.md)

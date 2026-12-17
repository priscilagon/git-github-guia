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

⬅️ [02 · Instalação e configuração](02-instalacao-configuracao.md) · ➡️ [04 · Branches](04-branches.md)

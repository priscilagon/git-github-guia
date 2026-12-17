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

⬅️ [01 · Conceitos](01-conceitos.md) · ➡️ [03 · Comandos básicos](03-comandos-basicos.md)

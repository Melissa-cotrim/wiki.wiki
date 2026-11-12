
# 💻 Git – Sistema de Controlo de Versões

<p align="center">
  <img src="https://git-scm.com/images/logos/downloads/Git-Logo-2Color.png" width="180">
</p>

> 📌 Guia de instalação, configuração e utilização do Git.

---

## 📖 1. Introdução

O **Git** é um sistema de controlo de versões distribuído que permite acompanhar alterações em ficheiros e projetos ao longo do tempo.

É amplamente utilizado no desenvolvimento de software, facilitando a colaboração entre programadores e a gestão de diferentes versões de um projeto.

### ⭐ Principais vantagens

- 🔄 Histórico de alterações.
- 👥 Trabalho colaborativo.
- 📁 Organização de projetos.
- 🌿 Criação de branches.
- 🔙 Recuperação de versões anteriores.
- ☁️ Integração com o GitHub.

## ⚙️ 2. Instalação

O Git está disponível para Windows, Linux e macOS.

### 🪟 Windows

1. Aceder a https://git-scm.com/
2. Descarregar o instalador.
3. Executar o ficheiro.
4. Seguir as instruções de instalação.
5. Abrir o Git Bash.

### 🐧 Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install git
```

### 🍎 macOS

```bash
brew install git
```

### ✅ Verificar a instalação

```bash
git --version
```

## 🔧 3. Configuração inicial

Antes de utilizar o Git, é necessário configurar o nome e o email do utilizador.

```bash
git config --global user.name "O Teu Nome"
git config --global user.email "email@exemplo.com"
```

Consultar as configurações:

```bash
git config --list
```

## 📁 4. Criar um repositório

Um repositório permite armazenar e acompanhar as alterações de um projeto.

```bash
mkdir meu-projeto
cd meu-projeto
git init
```

Verificar o estado do repositório:

```bash
git status
```

## 💾 5. Gestão de alterações

O Git permite registar as alterações realizadas nos ficheiros através de commits.

### Adicionar ficheiros

```bash
git add .
```

### Criar um commit

```bash
git commit -m "Descrição das alterações"
```

### Consultar o histórico

```bash
git log --oneline
```

💡 **Nota:** Um commit representa um registo das alterações realizadas no projeto.

## 🌿 6. Branches e Merge

As branches permitem desenvolver funcionalidades de forma independente, sem modificar diretamente a versão principal.

### Criar uma branch

```bash
git switch -c nova-funcionalidade
```

### Voltar à branch principal

```bash
git switch main
```

### Integrar alterações

```bash
git merge nova-funcionalidade
```

💡 **Nota:** O merge permite juntar as alterações de diferentes branches.

## ☁️ 7. Integração com o GitHub

<p align="center">
  <img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" width="110">
</p>

O **GitHub** é uma plataforma online que permite alojar repositórios Git e facilitar a colaboração entre utilizadores.

🌐 Site oficial: https://github.com/

### Associar um repositório ao GitHub

```bash
git remote add origin URL_DO_REPOSITORIO
```

### Enviar alterações

```bash
git push -u origin main
```

### Obter alterações

```bash
git pull origin main
```

### Clonar um repositório

```bash
git clone URL_DO_REPOSITORIO
```

## 👥 8. Trabalho colaborativo

O Git facilita o desenvolvimento de projetos em equipa através de um processo organizado:

1. Criar ou clonar um repositório.
2. Criar uma branch para cada tarefa.
3. Realizar as alterações necessárias.
4. Registar as alterações através de commits.
5. Enviar a branch para o GitHub.
6. Criar um Pull Request.
7. Rever e integrar as alterações.

🔎 **Pull Request:** permite analisar e aprovar alterações antes de serem integradas no projeto principal.

## 📋 9. Comandos essenciais

| Comando | Descrição |
|---|---|
| `git init` | Inicializar repositório |
| `git clone` | Clonar repositório |
| `git status` | Consultar estado |
| `git add .` | Adicionar alterações |
| `git commit` | Registar alterações |
| `git log` | Consultar histórico |
| `git branch` | Consultar branches |
| `git switch` | Mudar de branch |
| `git merge` | Integrar branches |
| `git push` | Enviar alterações |
| `git pull` | Obter alterações |
| `git fetch` | Obter atualizações remotas |

## 🛡️ 10. Boas práticas

- ✅ Utilizar mensagens de commit claras.
- ✅ Realizar commits regularmente.
- ✅ Criar branches para novas funcionalidades.
- ✅ Atualizar o repositório antes de trabalhar.
- ✅ Rever alterações antes de as integrar.
- 🔒 Nunca partilhar palavras-passe ou credenciais.

## 🎯 11. Conclusão

O Git é uma ferramenta essencial para o controlo de versões e desenvolvimento colaborativo de software.

As suas funcionalidades permitem gerir alterações, organizar projetos, recuperar versões anteriores e facilitar o trabalho em equipa.

A integração com o GitHub torna o desenvolvimento mais eficiente, organizado e acessível.

## 📚 12. Referências

- 🔗 [Git – Site oficial](https://git-scm.com/)
- 📖 [Documentação do Git](https://git-scm.com/doc)
- 📘 [Livro Pro Git](https://git-scm.com/book/pt-pt/v2)
- 🐙 [Documentação do GitHub](https://docs.github.com/)
- 🎓 [GitHub Skills](https://skills.github.com/)

---

<p align="center">
  <b>💻 Git Wiki | Guia de utilização e controlo de versões</b>
</p>

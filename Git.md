
# Git – Sistema de Controlo de Versões

## 1. Introdução

Git é um sistema de controlo de versões distribuído que permite acompanhar alterações nos ficheiros de um projeto.

É utilizado para desenvolver projetos individualmente ou em equipa.

### Vantagens
- Histórico de alterações.
- Recuperação de versões anteriores.
- Trabalho colaborativo.
- Desenvolvimento em diferentes branches.
- Integração com GitHub.

Site oficial: https://git-scm.com/

## 2. Instalação no Windows

1. Aceder a https://git-scm.com/download/win
2. Descarregar o instalador.
3. Executar o ficheiro.
4. Seguir as instruções.
5. Abrir o Git Bash.
6. Verificar a instalação.

```bash
git --version
```

## 3. Instalação no Linux

Em Ubuntu ou Debian:

```bash
sudo apt update
sudo apt install git
```

Verificar a instalação:

```bash
git --version
```

## 4. Configuração inicial

Definir o nome:

```bash
git config --global user.name "O Teu Nome"
```

Definir o email:

```bash
git config --global user.email "teuemail@email.com"
```

Consultar configurações:

```bash
git config --list
```

## 5. Criar um repositório

Criar uma pasta:

```bash
mkdir projeto
cd projeto
```

Inicializar o Git:

```bash
git init
```

O comando git init cria um novo repositório Git.

## 6. Adicionar ficheiros

Para adicionar um ficheiro:

```bash
git add ficheiro.txt
```

Para adicionar todos os ficheiros:

```bash
git add .
```

Consultar o estado:

```bash
git status
```

## 7. Criar commits

Um commit regista um conjunto de alterações no histórico do repositório.

```bash
git commit -m "Primeiro commit"
```

Consultar o histórico:

```bash
git log
```

## 8. Branches

As branches permitem trabalhar em funcionalidades diferentes sem modificar diretamente a branch principal.

### Criar branch

```bash
git branch nova-funcionalidade
```

### Mudar de branch

```bash
git switch nova-funcionalidade
```

### Criar e mudar de branch

```bash
git switch -c nova-funcionalidade
```

### Consultar branches

```bash
git branch
```

## 9. Merge

O merge permite juntar alterações de diferentes branches.

Exemplo:

```bash
git switch main
git merge nova-funcionalidade
```

Se existirem conflitos, será necessário resolver as diferenças nos ficheiros e criar um novo commit.

## 10. Ligar Git ao GitHub

Criar primeiro um repositório no GitHub.

Depois, no terminal:

```bash
git remote add origin URL_DO_REPOSITORIO
```

Consultar os repositórios remotos:

```bash
git remote -v
```

Enviar os ficheiros:

```bash
git push -u origin main
```

## 11. Obter alterações do GitHub

Para descarregar alterações do repositório remoto:

```bash
git pull origin main
```

Para copiar um repositório existente:

```bash
git clone URL_DO_REPOSITORIO
```

## 12. Comandos mais utilizados

| Comando | Função |
|---|---|
| git init | Criar repositório |
| git clone | Clonar repositório |
| git status | Consultar estado |
| git add | Adicionar alterações |
| git commit | Guardar alterações |
| git log | Consultar histórico |
| git branch | Gerir branches |
| git switch | Mudar de branch |
| git merge | Juntar branches |
| git push | Enviar alterações |
| git pull | Obter alterações |
| git remote | Gerir repositórios remotos |

## 13. Conclusão

O Git é uma ferramenta fundamental para o desenvolvimento de software, permitindo controlar versões, colaborar com outras pessoas e organizar projetos.

A integração com GitHub facilita a partilha e o trabalho em equipa.

## Referências

- https://git-scm.com/
- https://git-scm.com/book/pt-pt/v2
- https://docs.github.com/

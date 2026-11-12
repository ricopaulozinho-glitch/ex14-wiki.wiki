
# Administração Básica de Linux

## 1. Introdução

Linux é um sistema operativo de código aberto muito utilizado em servidores, computadores e sistemas informáticos.

Existem várias distribuições Linux, como Ubuntu, Debian, Fedora e Linux Mint.

## 2. Estrutura de diretórios

O Linux organiza os seus ficheiros através de uma estrutura hierárquica.

| Diretório | Função |
|---|---|
| / | Diretório principal |
| /home | Pastas dos utilizadores |
| /root | Pasta do administrador |
| /etc | Ficheiros de configuração |
| /bin | Comandos essenciais |
| /var | Dados variáveis e logs |
| /tmp | Ficheiros temporários |
| /usr | Programas e bibliotecas |
| /dev | Dispositivos |

## 3. Comandos básicos

### Consultar diretório atual

```bash
pwd
```

### Listar ficheiros

```bash
ls
ls -la
```

### Mudar de diretório

```bash
cd /home
```

### Criar diretório

```bash
mkdir pasta
```

### Criar ficheiro

```bash
touch ficheiro.txt
```

### Copiar ficheiro

```bash
cp ficheiro.txt copia.txt
```

### Mover ou renomear ficheiro

```bash
mv ficheiro.txt novo_nome.txt
```

### Eliminar ficheiro

```bash
rm ficheiro.txt
```

### Eliminar diretório vazio

```bash
rmdir pasta
```

### Limpar terminal

```bash
clear
```

## 4. Gestão de utilizadores

O Linux permite criar, modificar e eliminar utilizadores.

### Criar utilizador

```bash
sudo adduser aluno
```

### Eliminar utilizador

```bash
sudo deluser aluno
```

### Alterar palavra-passe

```bash
sudo passwd aluno
```

### Consultar utilizadores

```bash
cat /etc/passwd
```

## 5. Gestão de grupos

Os grupos permitem organizar utilizadores e atribuir permissões.

### Criar grupo

```bash
sudo groupadd alunos
```

### Adicionar utilizador a um grupo

```bash
sudo usermod -aG alunos aluno
```

### Consultar grupos

```bash
groups aluno
```

### Eliminar grupo

```bash
sudo groupdel alunos
```

## 6. Permissões de ficheiros

O Linux utiliza três categorias de permissões:

- r: leitura (Read)
- w: escrita (Write)
- x: execução (Execute)

As permissões são aplicadas a:

- u: proprietário (User)
- g: grupo (Group)
- o: outros (Others)

### Consultar permissões

```bash
ls -l
```

### Alterar permissões

```bash
chmod 755 ficheiro.sh
```

### Alterar proprietário

```bash
sudo chown aluno ficheiro.txt
```

## 7. Instalação de programas

Em distribuições Ubuntu e Debian utiliza-se o gestor de pacotes APT.

### Atualizar lista de pacotes

```bash
sudo apt update
```

### Atualizar programas

```bash
sudo apt upgrade
```

### Instalar programa

```bash
sudo apt install nome_programa
```

### Remover programa

```bash
sudo apt remove nome_programa
```

## 8. Gestão de processos

Um processo é um programa em execução.

### Consultar processos

```bash
ps aux
```

### Consultar processos em tempo real

```bash
top
```

### Terminar um processo

```bash
kill PID
```

### Consultar utilização de memória

```bash
free -h
```

## 9. Configuração de rede

### Consultar interfaces de rede

```bash
ip addr
```

### Consultar configuração de rotas

```bash
ip route
```

### Testar ligação à Internet

```bash
ping -c 4 google.com
```

### Consultar nome do computador

```bash
hostname
```

## 10. Conclusão

A administração básica de Linux permite gerir utilizadores, ficheiros, permissões, programas, processos e configurações de rede.

O conhecimento destes comandos é essencial para a administração de sistemas informáticos.

## Referências

- https://ubuntu.com/tutorials
- https://www.debian.org/doc/
- https://man7.org/linux/man-pages/

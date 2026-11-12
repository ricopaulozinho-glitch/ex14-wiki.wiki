
# VirtualBox – Manual de Utilização

## 1. Introdução

O Oracle VM VirtualBox é um software de virtualização que permite criar e executar máquinas virtuais num computador físico.

Uma máquina virtual funciona como um computador independente, podendo executar sistemas operativos como Windows e Linux.

### Vantagens
- Executar vários sistemas operativos no mesmo computador.
- Testar programas em ambientes isolados.
- Aprender administração de sistemas.
- Criar cópias de máquinas virtuais.
- Testar configurações sem alterar o sistema principal.

## 2. Instalação no Windows

1. Aceder ao site oficial: https://www.virtualbox.org/
2. Selecionar Downloads.
3. Escolher Windows hosts.
4. Descarregar o instalador.
5. Executar o ficheiro descarregado.
6. Seguir os passos apresentados.
7. Aceitar a instalação dos componentes de rede quando necessário.
8. Concluir a instalação.
9. Abrir o VirtualBox.

## 3. Instalação no Linux Ubuntu

Abrir o terminal e executar:

```bash
sudo apt update
sudo apt upgrade
sudo apt install virtualbox
```

Para verificar a instalação:

```bash
virtualbox --help
```

Também é possível consultar as instruções de instalação no site oficial.

## 4. Criação de uma máquina virtual

1. Abrir o VirtualBox.
2. Selecionar a opção New.
3. Introduzir o nome da máquina virtual.
4. Escolher o tipo de sistema operativo.
5. Selecionar a imagem ISO de instalação.
6. Definir a quantidade de memória RAM.
7. Definir o número de processadores.
8. Criar um disco rígido virtual.
9. Escolher o formato VDI.
10. Selecionar a opção de tamanho dinâmico.
11. Definir o espaço em disco.
12. Carregar em Finish.

## 5. Configuração da máquina virtual

Depois de criar a máquina virtual, podemos alterar as suas configurações.

### Memória RAM
Permite definir a quantidade de memória utilizada pela máquina virtual.

### Processadores
Permite escolher o número de processadores virtuais.

### Disco
Permite adicionar ou alterar discos virtuais.

### Rede
Existem diferentes modos de rede:

- NAT: permite acesso à Internet através do computador anfitrião.
- Bridged Adapter: permite que a máquina virtual apareça na rede como outro computador.
- Host-only Adapter: permite comunicação entre o anfitrião e a máquina virtual através de uma rede privada.

### USB
Permite configurar a utilização de dispositivos USB na máquina virtual.

## 6. Instalação de um sistema operativo

1. Descarregar uma imagem ISO do sistema operativo.
2. Abrir as definições da máquina virtual.
3. Aceder a Storage.
4. Selecionar a unidade ótica virtual.
5. Escolher a imagem ISO.
6. Iniciar a máquina virtual.
7. Seguir o processo de instalação do sistema operativo.

## 7. Clonagem de máquinas virtuais

A clonagem permite criar uma cópia de uma máquina virtual existente.

Procedimento:

1. Desligar a máquina virtual.
2. Selecionar a máquina no VirtualBox.
3. Abrir o menu de opções.
4. Escolher Clone.
5. Definir o nome da nova máquina.
6. Escolher Full Clone ou Linked Clone.
7. Confirmar a operação.

### Tipos de clonagem

- Full Clone: cria uma cópia independente.
- Linked Clone: utiliza discos associados à máquina original, permitindo poupar espaço.

## 8. Snapshots

Os snapshots permitem guardar o estado de uma máquina virtual num determinado momento.

Para criar um snapshot:

1. Selecionar a máquina virtual.
2. Abrir a secção Snapshots.
3. Selecionar Take.
4. Introduzir uma descrição.
5. Confirmar.

É possível restaurar a máquina para um estado anterior.

## 9. Partilha de pastas

1. Selecionar a máquina virtual.
2. Abrir Settings.
3. Escolher Shared Folders.
4. Adicionar uma pasta do computador anfitrião.
5. Definir o caminho da pasta.
6. Ativar Auto-mount, se necessário.
7. Confirmar.

Para algumas funcionalidades de integração, pode ser necessário instalar o Guest Additions.

## 10. Conclusão

O VirtualBox é uma ferramenta útil para criar ambientes virtuais, testar sistemas operativos e aprender administração de sistemas sem necessitar de vários computadores físicos.

## Referências

- https://www.virtualbox.org/
- https://www.virtualbox.org/manual/

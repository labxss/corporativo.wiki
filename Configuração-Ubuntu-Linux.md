# Configuração de Servidor

Este documento descreve a configuração de um servidor Linux com diversas ferramentas essenciais para análise de sistema, desenvolvimento, gerenciamento de arquivos, e mais.

## Atualização do Sistema

```sh
sudo apt update
sudo apt upgrade -y
```

## Ferramentas de Análise de Sistema

```sh
sudo apt install eza -y  # Lista formatada com estilo
sudo apt install ncdu -y  # Analisa espaço do disco
sudo apt install ranger -y  # Gerenciador de arquivos em texto
sudo apt install htop -y  # Monitor de processos interativo
sudo apt install bashtop -y  # Alternativa ao htop e top
sudo apt install btop -y  # Monitoramento com interface gráfica
sudo apt install duf -y  # Utilitário de disco
```

## Utilitários de CLI

```sh
sudo apt install rename -y  # Renomeia arquivos em lote
sudo apt install tree -y  # Exibe árvore de diretórios
sudo apt install curl -y  # Transferência de dados com URL
sudo apt install wget -y  # Download de arquivos HTTP
sudo apt install tldr -y  # Exemplos práticos no terminal
sudo apt install git -y  # Controle de versão
sudo apt install screen -y  # Multiplexer de terminal
sudo apt install tmux -y  # Alternativa ao screen
sudo apt install fzf -y  # Pesquisa fuzzy no terminal
```

## Editores de Texto

```sh
sudo apt install vim -y  # Editor de texto modal
sudo apt install micro -y  # Editor moderno para terminal
sudo apt install bat -y  # Cat com destaque de sintaxe
```

## Ferramentas de Desenvolvimento

```sh
sudo apt install gfortran -y  # Compilador Fortran GNU
sudo apt install jq -y  # Processador JSON linha de comando
```

## Gerenciamento de Software

```sh
sudo apt install nettools -y  # Ferramentas de rede
sudo apt install podman -y  # Alternativa ao Docker
```

## Emuladores de Terminal

```sh
sudo apt install kitty -y  # Emulador de terminal
sudo apt install tilix -y  # Emulador com múltiplas janelas
```

## Ferramentas Multimídia

```sh
sudo apt install feh -y  # Visualizador de imagens
sudo apt install mplayer -y  # Reprodutor de mídia
sudo apt install mpv -y  # Reprodutor avançado
sudo apt install cacaview -y  # Exibição de ASCII art
```

## Ferramentas de Sistema de Arquivos

```sh
sudo apt install plocate -y  # Localização rápida de arquivos
sudo apt install ripgrep -y  # Pesquisa recursiva
sudo apt install libreoffice -y  # Suite de escritório
```

## Ferramentas para Web

```sh
sudo apt install elinks -y  # Navegador em modo texto
sudo apt install net-tools -y  # Ferramentas de rede
sudo apt-get install openssh-server -y  # Servidor SSH
```

## Ferramentas de Armazenamento

```sh
sudo apt install nautilus-dropbox -y  # Integração do Dropbox com Nautilus
```

## Ferramentas de Conexão e Rede

```sh
sudo apt-get install openssh-client -y  # Cliente SSH
sudo apt install lftp -y  # Cliente FTP
```

## Emulação de Windows

```sh
sudo apt install wine -y  # Executa programas Windows
sudo dpkg --add-architecture i386
sudo apt update && sudo apt install wine32 -y  # Versão 32 bits
```

## Instalação do PostgreSQL

```sh
sudo apt install postgresql postgresql-contrib -y
sudo -u postgres createuser --interactive
sudo -u postgres createdb bdsus
```

## Configuração do PostgreSQL

```sh
file=$(locate postgresql.conf | grep -v sample | head -1)
sudo sed -i 's/#listen_addresses/listen_addresses/g' $file 
sudo sed -i 's/localhost/*/g' $file 
```

## Instalação do Apache, MySQL e PHPMyAdmin

```sh
sudo apt-get update -y && sudo apt-get upgrade -y
sudo apt-get install apache2 apache2-doc apache2-utils libexpat1 ssl-cert -y
sudo apt-get install libapache2-mod-php php php-common php-curl php-dev php-gd php-pear php-imagick php-mcrypt php-mysql php-ps php-pspell php8.3-xml -y
sudo apt-get install mysql-server mysql-client -y
sudo apt-get install phpmyadmin -y
```

## Configurações e Permissões

```sh
sudo chown -R www-data:www-data /var/www
sudo a2enmod rewrite
sudo phpenmod mcrypt
service apache2 restart
```

## Outras Ferramentas

```sh
sudo apt install browsh -y
sudo apt install yewtube -y
sudo apt install kile -y
sudo apt-get install r-base -y
sudo apt autoremove -y
```

## Softwares via Snap

```sh
sudo snap install dbeaver-ce
sudo snap install okular
sudo snap install vlc
sudo snap install gimp
sudo snap install jabref
sudo snap install opera
sudo snap install rstudio --classic
sudo snap install code --classic
sudo snap install dropbox --classic
```

## Instalação de Localizadores

```sh
sudo apt install fdfind -y
sudo apt install mlocate -y
sudo apt install postgresql -y
```

---

Esse documento fornece um guia detalhado para a configuração de um ambiente de servidor completo, desde ferramentas básicas até bancos de dados e desenvolvimento web.

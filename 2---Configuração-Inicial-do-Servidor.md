1. [Configuração Inicial de servidor com Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/configuracao-inicial-de-servidor-com-ubuntu-16-04-pt)

1. Instalando pacotes para ambiente de produção PHP
```sh
sudo apt update
```

```sh
sudo apt upgrade -y
```

```sh
sudo apt install software-properties-common curl libmcrypt4 libpcre3 supervisor -y
```
```sh
sudo apt install php7.2-cli php7.2 php7.2-pgsql php7.2-sqlite3 php7.2-gd php7.2-curl php-memcached php7.2-imap php7.2-mysql php7.2-mbstring php7.2-zip php7.2-bcmath php7.2-soap php7.2-intl php7.2-readline php7.2-xml -y
```

```sh
curl -sS https://getcomposer.org/installer | php
```

```sh
sudo mv composer.phar /usr/local/bin/composer
```

```sh
sudo apt install postgresql -y
```

```sh
sudo apt install letsencrypt python-certbot-apache -y
```

```sh
su postgres
```

```sh
psql
```

```sh
\password
```

```sh
123 # <- 2x
```

```sh
\q
```

```sh
exit
```

```sh
sudo a2enmod rewrite
```

```sh
systemctl restart apache2
```
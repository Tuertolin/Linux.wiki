# Installation requirements

[https://github.com/Cocolabs-SAS/cocorico/blob/master/doc/installation.md](https://github.com/Cocolabs-SAS/cocorico/blob/master/doc/installation.md)

## Apache 2 (or Nginx)

Activate following modules

- mod_headers
- mod_rewrite
- mod_ssl
Create your virtual host: [dev virtual host sample](https://github.com/Cocolabs-SAS/cocorico/blob/master/doc/virtual-hosts.md)

1. Installing Apache 2

`~$ sudo apt update`

`~$ sudo apt upgrade`

`~$ sudo apt-get install apache2`

2. Activate modules

`~$ sudo a2enmod headers`

`~$ sudo a2enmod rewrite`

`~$ sudo a2enmod ssl`
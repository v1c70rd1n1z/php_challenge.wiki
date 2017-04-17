# Installation Guide

## Requirements

Before you clone our git repository, make sure you have already installed an Apache (or similar) at your machine. We suggest [XAMPP](https://www.apachefriends.org/download.html). The entire installation guid is based on Windows OS simulation.

1. Get Xampp
`https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/7.1.1/xampp-win32-7.1.1-0-VC14.zip/download`
2. Unzip Xampp at your C: location
`C:\xampp\`
3. Set and Environment Variables
`Start > Type: Variables > Select "Edit Environment Variables" > Advanced > Environment Variables > At section "Environment Variables", change "Path" > Add "C:\xampp\php"`
4. Open Windows Prompt (CMD) and move to C:\xampp\php\. Type:
`php -r "eval('?>'.file_get_contents('https://getcomposer.org/installer'));" echo @php "%~dp0composer.phar" %*>composer.bat`
4. Uncomment this line on your C:\xampp\php\php.ini:
`extension=php_openssl.dll`
3. Set and Environment Variables
`Start > Type: Variables > Select "Edit Environment Variables" > Advanced > Environment Variables > At section "Environment Variables", change "Path" > Add "C:\Program Files\Git\bin"`
5. On CMD go to C:\xampp\htdocs and type to test composer and git:
`composer –V
git --version`
6. 
6. Type:
`composer create-project symfony/framework-standard-edition php_challenge
host: <ENTER>
port: <ENTER>
name: php_callenge
user: <ENTER>
password: <ENTER>
transport: <ENTER>
host: <ENTER>
user: <ENTER>
password: <ENTER>
secret: PhPChaLLengEs2IT`
7. No terminal, na pasta php_challenge, crie o banco de dados:
`php bin/console doctrine:database:create`
8. Criar o banco a partir do mapeamento
php bin/console doctrine:schema:update --force
9. Baixar "vendors":



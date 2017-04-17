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
5. Uncomment this line on your C:\xampp\php\php.ini:
`extension=php_openssl.dll`
6. Set and Environment Variables
`Start > Type: Variables > Select "Edit Environment Variables" > Advanced > Environment Variables > At section "Environment Variables", change "Path" > Add "C:\Program Files\Git\bin"`
7. On CMD go to C:\xampp\htdocs and type to test composer and git:
`composer –V
git --version`
8. Create a new project:
`composer create-project symfony/framework-standard-edition php_challenge`
9. No terminal, na pasta php_challenge, crie o banco de dados:
`php bin/console doctrine:database:create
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
10. Create database from ORM Doctrine Mapping
`php bin/console doctrine:schema:update --force`
11. Paste our git repository at C:\xampp\htdocs\php_challenge
12. Update Composer from php_challenge folder at CMD:
`composer update` and `composer install`
13. Starts Apache, Mysql at xampp-control
14. On CMD at C:\xampp\htdocs\php_challenge, run:
`php bin/consoler server:run`
15. Access on your browser the link showed at previous step.

Enjoy :)

victor.diniz.ti@gmail.com

# Screenshots
![Main](https://preview.ibb.co/cjKj35/main.png)
![Files](https://preview.ibb.co/dWocO5/files.png)
![Upload](https://preview.ibb.co/k0XtwQ/upload.png)
![Database](https://image.ibb.co/fSJNqk/database.png)
![Rest All](https://preview.ibb.co/hHsRGQ/rest_people.png)
![Rest One](https://preview.ibb.co/dRETVk/rest_person.png)
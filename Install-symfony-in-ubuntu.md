Open terminal

Before install, check you have PHP CLI, with enabled php-xml
if needed use `sudo apt-get install php-xml`

## 1. Install Composer
> `sudo apt install composer`

Global install
> `curl -sS https://getcomposer.org/installer | php`

> `sudo mv composer.phar /usr/local/bin/composer`

> `cp /usr/local/bin/composer ~/.symfony/composer/composer.phar`


## 2. Install Symfony
> `wget https://get.symfony.com/cli/installer -O - | bash`

_After that you can install it globally:_ 
> `sudo mv /home/ubuntu/.symfony/bin/symfony /usr/local/bin/symfony`


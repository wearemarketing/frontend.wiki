# Useful commands #

Start Composer install without memory limit

```zsh
php -d memory_limit=-1 $(which composer) install
```
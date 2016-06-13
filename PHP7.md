Here are some commonly used commands for installing extension under php7.

### Install from PECL

Some extensions now support php7 in the stable versions:

```sh
phpbrew ext install apcu stable
phpbrew ext install xdebug stable
phpbrew ext install memcached stable -- --disable-memcached-sasl
phpbrew ext install redis stable
```

### Install from GitHub
To install redis extension

    phpbrew ext install github:phpredis/phpredis php7

To install memcached extension

    phpbrew ext install github:php-memcached-dev/php-memcached php7 -- --disable-memcached-sasl

To install APCu extension

    phpbrew ext install github:krakjoe/apcu

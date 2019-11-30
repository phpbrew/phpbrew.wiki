This page lists the dependencies for each variant, you can select the minimum installation for your system.

## +curl

**Ubuntu 16.04 and newer:**

    apt-get install libcurl4-openssl-dev

## +gd

**Ubuntu 14.04:**

    apt-get install libgd-dev libgd3

**Ubuntu 16.04:**

    apt-get install libjpeg8-dev libpng12-dev libfreetype6-dev

**Ubuntu 16.10 and newer:**

    apt-get install libjpeg8-dev libpng-dev libfreetype6-dev

## +gmp

**Ubuntu 16.04 and newer:**

    apt-get install libgmp-dev

## +imap

**Ubuntu 16.04 and newer:**

    apt-get install libc-client2007e libc-client2007e-dev libkrb5-dev

## +intl

**Ubuntu 16.04 and newer:**

    apt-get install libicu-dev

## +ldap

**Ubuntu 16.04 and newer:**

    apt-get install libldap2-dev

## +mbstring

As of PHP 7.4, the Oniguruma library is no longer bundled with PHP (see [php/php-src#3795](https://github.com/php/php-src/pull/3795)).

**Ubuntu 16.04 and newer:**

    apt-get install libonig-dev

## +openssl

Note that:
- PHP 5.6 and older require OpenSSL 1.0 and do not support OpenSSL 1.1.
- As of Ubuntu 18.04, OpenSSL 1.1 is shipped.

**Ubuntu 14.04 and newer:**

    apt-get install libssl-dev

## +pgsql

**Ubuntu 16.04 and newer:**

    apt-get install libpq5 libpq-dev

## +sqlite

**Ubuntu 16.04 and newer:**

    apt-get install libsqlite3-dev

## +zip

As of PHP 7.3, [building against the bundled libzip is discouraged](https://www.php.net/manual/en/zip.installation.php).

**Ubuntu 16.04:**

    apt-get install libzip4 libzip-dev

**Ubuntu 16.10 and newer:**

    apt-get install libzip5 libzip-dev
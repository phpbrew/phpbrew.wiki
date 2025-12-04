These requirements are for you to run phpbrew and build your PHP. To build your PHP, you need a lot of libraries installed on your system.

The instructions below help you to get things done. Please note that this document may not apply to the versions still under development, and you may need to install some libraries which are not listed here for certain extensions.

## Platform support

* Mac OS 10.5+
* Ubuntu
* Debian
* RHEL / CentOS / Rocky Linux / AlmaLinux
* Fedora
* openSUSE Tumbleweed/Leap
* Manjaro/Arch Linux

## Dependencies

* PHP5.3+
* bz2
* curl
* gcc, binutils, autoconf, libxml, zlib, readline

## Mac OS X Requirement

### HomeBrew

```
xcode-select --install
brew install autoconf pkg-config bzip2 zlib openssl@3 oniguruma readline libzip libxml2 php
```

## Ubuntu Requirements

The following requirements will satisfy the `+neutral` and `+default` variant.

### Ubuntu 22.04

```sh
sudo apt-get install \
  build-essential \
  libbz2-dev \
  libreadline-dev \
  libsqlite3-dev \
  libcurl4-gnutls-dev \
  libzip-dev \
  libssl-dev \
  libxml2-dev \
  libxslt-dev \
  php8.1-cli \
  php8.1-bz2 \
  php8.1-xml \
  pkg-config
```

### Ubuntu 20.04

```sh
sudo apt-get install \
  build-essential \
  libbz2-dev \
  libreadline-dev \
  libsqlite3-dev \
  libcurl4-gnutls-dev \
  libzip-dev \
  libssl-dev \
  libxml2-dev \
  libxslt-dev \
  libonig-dev \
  php7.4-cli \
  php7.4-bz2 \
  php7.4-xml \
  pkg-config
```

### Ubuntu 18.04

```sh
sudo apt-get install \
  build-essential \
  libbz2-dev \
  libreadline-dev \
  libsqlite3-dev \
  libcurl4-gnutls-dev \
  libzip-dev \
  libssl-dev \
  libxml2-dev \
  libxslt-dev \
  php7.2-cli \
  php7.2-bz2 \
  php7.2-xml \
  pkg-config
```

Notes:

1. `build-essential` provides the toolchain needed for building PHP and extensions from the source.
2. `libbz2-dev` is required for PHPBrew to be able to unpack PHP distribution archives.
3. `libsqlite3-dev` is required since the SQLite3 extension is [enabled by default](https://www.php.net/manual/en/sqlite3.installation.php) since PHP 5.3.
4. `libssl-dev` is required for PHPBrew to be able to download PHP distribution archives over HTTPS.
5. `libxml2-dev` and `libxslt-dev` are required for PHPBrew to be able to parse PEAR package definitions in XML.
6. `pkg-config` is required for the PHP build scripts to discover installed build dependencies.

### Ubuntu 16.04

```
sudo apt-get install \
  build-essential \
  libbz2-dev \
  libreadline-dev \
  libsqlite3-dev \
  libssl-dev \
  libxml2-dev \
  libxslt1-dev \
  php7.0-cli \
  php7.0-bz2 \
  php7.0-xml \
  pkg-config
```

### Ubuntu 14.04 and older

**Please note that you need to disable the Suhosin patch to run PHPBrew.**

```
sudo apt-get install \
  build-essential \
  libbz2-dev \
  libreadline-dev \
  libsqlite3-dev \
  libssl-dev \
  libxml2-dev \
  libxslt1-dev \
  php5-cli \
  php5-bz2 \
  php5-xml \
  pkg-config
```

## Debian Requirements

The following is the minimum requirements for PHPBrew to be able to build PHP versions with the `+default` variant.
As an extra bonus, the command below doesn't install apache2, which is a dependency for PHP in Debian!
It has been tested with Debian 9, 10 and 11.

### Debian 9
```
sudo apt install php7.0 php7.0-common php7.0-cli php7.0-fpm \
    build-essential autoconf automake autotools-dev re2c \
    libxml2 libxml2-dev libssl-dev openssl gettext libicu-dev \
    libmcrypt-dev libmcrypt4 libmhash-dev libmhash2 libfreetype6 \
    libfreetype6-dev libgd-dev libgd3 libpng-dev libpng16-16 libjpeg-dev \
    libxpm4 libltdl7 libltdl-dev libreadline-dev libxslt1-dev \
    php7.0-bz2 php7.0-xml libbz2-dev libcurl4-gnutls-dev libzip-dev
```

### Debian 10
```
sudo apt install php7.3 php7.3-common php7.3-cli php7.3-fpm \
    build-essential autoconf automake autotools-dev re2c \
    libxml2 libxml2-dev libssl-dev openssl gettext libicu-dev \
    libmcrypt-dev libmcrypt4 libmhash-dev libmhash2 libfreetype6 \
    libfreetype6-dev libgd-dev libgd3 libpng-dev libpng16-16 libjpeg-dev \
    libxpm4 libltdl7 libltdl-dev libreadline-dev libxslt1-dev \
    php7.3-bz2 php7.3-xml libbz2-dev libcurl4-gnutls-dev libzip-dev
```

### Debian 11
```
sudo apt install php7.4 php7.4-common php7.4-cli php7.4-fpm \
    build-essential autoconf automake autotools-dev re2c \
    libxml2 libxml2-dev libssl-dev openssl gettext libicu-dev \
    libmcrypt-dev libmcrypt4 libmhash-dev libmhash2 libfreetype6 \
    libfreetype6-dev libgd-dev libgd3 libpng-dev libpng16-16 libjpeg-dev \
    libxpm4 libltdl7 libltdl-dev libreadline-dev libxslt1-dev \
    php7.4-bz2 php7.4-xml libbz2-dev libcurl4-gnutls-dev libzip-dev
```

## Fedora/CentOS Requirements

### Fedora 34/CentOS 7
```
# these are equivalent to Debian's "build-essential"
sudo yum install make gcc gcc-c++ kernel-devel

sudo yum install php php-bz2 php-devel php-pear \
    bzip2-devel yum-utils libmcrypt-devel libpqxx-devel libxslt-devel pcre-devel \
    libcurl-devel libgsasl-devel openldap-devel \
    libzip-devel readline-devel
sudo yum-builddep php
```

### CentOS 8/Rocky Linux 8/AlmaLinux 8

```
sudo yum install epel-release
sudo yum config-manager --set-enabled powertools
sudo yum update

sudo yum install make gcc gcc-c++ kernel-devel

sudo yum install php-json php-bz2 php-devel php-pear \
    bzip2-devel yum-utils libmcrypt-devel libpq-devel libxslt-devel pcre-devel \
    libcurl-devel libgsasl-devel openldap-devel \
    libzip-devel readline-devel
sudo yum-builddep php
```

### CentOS 9/AlmaLinux 9

```
sudo yum install epel-release
sudo yum config-manager --set-enabled powertools
sudo yum config-manager --set-enabled crb
sudo yum update

sudo yum install make gcc gcc-c++ kernel-devel

sudo yum install php-json php-bz2 php-devel php-pear \
    bzip2-devel yum-utils libmcrypt-devel libpq-devel libxslt-devel pcre-devel \
    libcurl-devel libgsasl-devel openldap-devel \
    libzip-devel readline-devel
sudo yum-builddep php
```

### Fedora 35/Fedora 36/Fedora 37

```
sudo yum install make gcc gcc-c++ kernel-devel

sudo yum install php-json php-bz2 php-devel php-pear \
    bzip2-devel yum-utils libmcrypt-devel libpq-devel libxslt-devel pcre-devel \
    libcurl-devel libgsasl-devel openldap-devel \
    libzip-devel readline-devel
sudo yum-builddep php
```

To compile with `+apxs2`

```
sudo yum install httpd-devel
```

### Fedora 41/Fedora 42/Fedora 43
The basic requirements are the same as [Fedora 35/Fedora 36/Fedora 37](#fedora-35fedora-36fedora-37) but you need to install `oniguruma-devel` to avoid this kind of [issue](https://github.com/phpbrew/phpbrew/issues/1394#issue-2789991647).

```bash
sudo dnf install oniguruma-devel
```

## CentOS Requirement

**Please note that you need to disable suhosin patch to run phpbrew.**

CentOS package requirements are the same as Fedora

```
# CentOS/RHEL 8.x:
sudo yum install epel-release

# CentOS/RHEL 7.x:
sudo yum install epel-release
sudo rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm

# CentOS/RHEL 6.x:
sudo yum install epel-release
sudo rpm -Uvh https://mirror.webtatic.com/yum/el6/latest.rpm

# If you don't have php
sudo yum install --enablerepo=extras php php-bz2 php-xml libmhash
```

## openSUSE Tumbleweed/Leap

Before you start phpbrew installation:

```
sudo zypper in php7 php7-bz2 php7-phar php7-curl php7-openssl php7-json
```

For default and fpm variant installation:

```
sudo zypper in -t pattern devel_basis 
sudo zypper in libxml2-devel libopenssl-devel libbz2-devel libxslt-devel libcurl-devel libzip-devel bzip2 oniguruma-devel systemd-devel
```

To install

```
phpbrew install 7.0 +default +fpm -- --with-libdir=lib64
```

## Building development versions of PHP

In order to be able to build PHP from an arbitrary source tree (e.g. from a git branch), an additional set of dependencies is needed.

### HomeBrew

```
brew install bison re2c
```

### Ubuntu

```
sudo apt-get install bison re2c
```

### Fedora/CentOS

```
sudo yum install bison re2c
```

### Manjaro/Arch Linux

- Install php7.4+ , `pkg-config`
- Enable bz2 extension by un-commenting relevant entry `/etc/php/php.ini` file
- Here is the command for PHPBrew with `+default` variant:

```sh
sudo pacman -S openssl-1.1 php base-devel libxslt pkg-config
```

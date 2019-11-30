These requirements are for you to run phpbrew and build your PHP. To build your PHP, you need a lot of libraries installed on your system.

The instructions below help you to get things done. Please note that this document may not apply to the versions still under development, and you may need to install some libraries which are not listed here for certain extensions.

## Platform support

* Mac OS 10.5+
* Ubuntu
* Debian
* RHEL / CentOS

## Dependencies

* PHP5.3+
* curl
* gcc, binutils, autoconf, libxml, zlib, readline

## Mac OS X Requirement

### MacPorts

If you're running PHP5 as the system PHP:

```bash
port install curl automake autoconf icu depof:php5 depof:php5-gd mcrypt bison re2c gettext openssl
```

If you're running PHP7 as the system PHP:

```
port install curl automake autoconf icu depof:php72 depof:php72-gd mcrypt bison re2c gettext openssl
```

### HomeBrew

```bash
xcode-select --install
brew install automake autoconf curl pcre bison re2c mhash libtool icu4c gettext jpeg openssl libxml2 mcrypt gmp libevent
brew link icu4c
brew link --force openssl
brew link --force libxml2
```

## Ubuntu Requirements

The following requirements will satisfy the `+neutral` variant.

### Ubuntu 18.04

```sh
apt-get install -y \
  build-essential \
  libbz2-dev \
  libreadline-dev \
  libsqlite3-dev \
  libssl-dev \
  libxml2-dev \
  libxslt-dev \
  php7.2-cli \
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

```bash
apt-get install -y \
  build-essential \
  libbz2-dev \
  libreadline-dev \
  libsqlite3-dev \
  libssl-dev \
  libxml2-dev \
  libxslt1-dev \
  php7.0-cli \
  pkg-config
```

To install the build dependencies for php7.2 in ubuntu, you can do:

add the source section in the source.list:

```sh
vim /etc/apt/sources.list # uncomment the deb-src lines
apt-get update # update the package index
```

then install the build dependencies for building php7.2

```sh
apt-get build-dep -y php7.2
```

if you only want to see the dependencies, you use apt-rdepends to see the build dependencies:

```sh
apt-get install -y apt-rdepends
apt-rdepends --build-depends php7.2
```

### Ubuntu 13.04 & 14.04

**Please note that you need to disable suhosin patch to run phpbrew.**

#### Install Medium Requirement (+gd +openssl +gettext +mhash +mcrypt +icu)

We'd suggest you to install the requirement below to avoid configure failure.

```bash
apt-get build-dep php5
apt-get install -y php5 php5-dev php-pear autoconf automake curl libcurl3-openssl-dev build-essential libxslt1-dev re2c libxml2 libxml2-dev php5-cli bison libbz2-dev libreadline-dev
apt-get install -y libfreetype6 libfreetype6-dev libpng12-0 libpng12-dev libjpeg-dev libjpeg8-dev libjpeg8  libgd-dev libgd3 libxpm4 libltdl7 libltdl-dev
apt-get install -y libssl-dev openssl
apt-get install -y gettext libgettextpo-dev libgettextpo0
apt-get install -y libicu-dev
apt-get install -y libmhash-dev libmhash2
apt-get install -y libmcrypt-dev libmcrypt4
```

#### Install Minimum Requirement (pure php without default variant)

**FOR ADVANCED USERS**

```bash
apt-get build-dep php5
apt-get install -y php5 php5-dev php-pear autoconf automake curl libcurl3-openssl-dev build-essential libxslt1-dev re2c libxml2 libxml2-dev php5-cli bison libbz2-dev libreadline-dev libicu-dev
```


#### Database-Related Requirement

With MySQL:

```bash
apt-get install mysql-server mysql-client libmysqlclient-dev libmysqld-dev
```

With PostgreSQL:

```bash
apt-get install postgresql postgresql-client postgresql-contrib
```

## Fedora/CentOS Requirements

```bash
yum install make automake gcc gcc-c++ kernel-devel # these are equivalent to Debian's "build-essential"
yum install php php-devel php-pear bzip2-devel yum-utils bison re2c libmcrypt-devel libpqxx-devel libxslt-devel pcre-devel libcurl-devel libgsasl-devel openldap-devel
yum-builddep php
```

To compile with `+apxs2`

```
yum install httpd-devel
```

## CentOS Requirement

**Please note that you need to disable suhosin patch to run phpbrew.**

CentOS package requirements are the same as Fedora

```bash
# CentOS/RHEL 7.x:
sudo rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm

# CentOS/RHEL 6.x:
sudo rpm -Uvh https://mirror.webtatic.com/yum/el6/latest.rpm

# If you don't have php
sudo yum install --enablerepo=webtatic php php-xml
wget http://pkgs.repoforge.org/rpmforge-release/rpmforge-release-0.5.2-2.el5.rf.x86_64.rpm
sudo rpm -Uvh rpmforge-release-0.5.2-2.el5.rf.x86_64.rpm
sudo yum install --enablerepo=rpmforge re2c libmhash
```

Reference: http://matome.naver.jp/odai/2133887830324055901

## openSUSE Tumbleweed

Before you start phpbrew installation:

```bash
sudo zypper in -y php7 php7-phar php7-curl php7-openssl
```

For default and fpm variant installation:

```bash
sudo zypper in -y -t pattern devel_basis 
sudo zypper in -y libxml2-devel libopenssl-devel libbz2-devel libmcrypt-devel libxslt-devel
```

To install

```bash
phpbrew install 7.0 +default +fpm -- --with-libdir=lib64
```
To show the information of an extension, simply run `ext show` command:

```
phpbrew ext show gmp
```

Which will show you the detailed information of `gmp` extension:

```
                Name: gmp
    Source Directory: /Users/c9s/.phpbrew/build/php-5.5.17/ext/gmp
              Config: /Users/c9s/.phpbrew/build/php-5.5.17/ext/gmp/config.m4
            INI File: /Users/c9s/.phpbrew/php/php-5.5.17/var/db/gmp.ini
           Extension: Core
                Zend: no
              Loaded: no

   Configure Options:

        --with-gmp[=DIR]                 for GNU MP support
```

To use the configure option for your installation, you may append the configure option after a `--` separator:

```
phpbrew ext install gmp -- --with-gmp=/opt/local
```

To see the details of a Pecl extension that is not downloaded yet, you may specify `--download` to download the extension from `pecl.php.net` if it does not exists:

```
phpbrew ext show --download xhprof
```

You can also install an extension from GitHub:

```
phpbrew ext install https://github.com/c9s/cssmin.git
```

To see more detailed output of the installation, you may add `--debug` option to the command

```
phpbrew ext install https://github.com/c9s/cssmin.git
```


To list the installed / loaded extension:

```
phpbrew --debug ext --show-options --show-path
```

To clean up the source diretory:

```
phpbrew ext clean opcache
```

And the `--purge` option will remove the whole directory of the extension directory:

```
phpbrew ext clean --purge opcache   # Delete whole extension source directory
```

### Fedora 64 bits

Passing `-- --with-libdir=lib64` may be required in some cases. Ex:

```
phpbrew ext install ldap -- --with-libdir=lib64
```
I have extensively worked to get this installed but it seems this important module is not supported - why ?
This after

    sudo apt-get install php5-fpm
    phpbrew install 5.4.38 +default +fpm +mysql

I simply get this:

    sudo phpbrew fpm start
    Did you mean 'app'? [Y/n] n
    Command fpm not found. available commands are: help, zsh, bash, meta, compile, archive, github:build-topics, app, init,        known, install, list, use, switch, each, config, info, env, extension, variants, path, cd, download, clean, update, ctags,    list-ini, self-update, remove, purge, off, switch-off

but even more bizarrely its here

    ls ~/.phpbrew/php/php-5.4.38/sbin


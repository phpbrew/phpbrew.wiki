[[Requirement]]



Cookbook
====================

GD support
----------

To compile php with gd library support:

    phpbrew install 5.4.12 +gd

This will detect paths of freetype, libpng, libjpeg library and expand to the options below:

    --with-gd=$prefix --with-png-dir=$prefix --with-jpeg-dir=$prefix --with-freetype-dir=/opt/local --enable-gd-native-ttf

If it shows references not found, you may speicify +gd variant with `shared` value. e.g.,

    phpbrew install 5.4.12 +gd=shared

The command above compiles your gd extension into gd.so (shared library)

Apache2 support
---------------

To compile php with apache2 SAPI support:

    phpbrew install 5.4.12 +apxs2

This will find your `apxs2` binary automatically.
If you have different `apxs2` under different paths on your system, you may
speicify apxs2 with the full path, for example if you need to compile your php with apache2 support (installed by Macports):

    phpbrew install 5.4.12 +apxs2=/opt/local/apache2/bin/apxs

This will patch the `configure` script to let you install the modphp module file
with different version. but you still have to modify the config file manually
if you need to change the php version.

Openssl support
------------------------------

If you want to compile php with openssl support, you just add the `openssl` variant

    phpbrew install 5.4.12 +openssl

And phpbrew will find your openssl include path automatically.

If you need to compile with speicific openssl library, simply add the path after the openssl variant:

    phpbrew install 5.4.12 +openssl=/opt/local

If you need to compile the openssl as a shared library:

    phpbrew install 5.4.12 +openssl=shared

Compile php with extra options
------------------------------

If you want to use extra configure options, which are not included in phpbrew variants,
You may append a `--` double dash to separate your custom options, e.g.,

    phpbrew install 5.4.12 -- --with-freetype-dir=/opt/local --with-png-dir=/opt/local



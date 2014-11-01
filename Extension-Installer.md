### Things About "extension name"

When we refer the "extension name", we are referring the extension name we used for `extension_loaded()`

Please note that the `basename(ext_dir)` does not equal to the extension name ("xxx".so).

The package name in package.xml does not equal to the extension name, we should respect the "providesextension" attribute.   e.g. `soap` extension.

We should always respect the extension name by the following sequence:

1. `providesextension` in the package.xml when `package.xml` is available.
2. extension name in the `config.m4`

### Extension Source Directory

The source directory is equal to the directory that contains a `config.m4` file.

Chances are, the package.xml might be located at the root directory and the `config.m4` might be in a subdirectory. e.g. `xhprof`
I read several articles since I had this issue : ext/openssl/openssl.lo] Error 1
I tried this after installing openssl 1.1.1 : 

`xport PKG_CONFIG_PATH=$HOME/openssl-1.1.1i/bin/lib/pkgconfig && phpbrew --debug install 5.6 +default`

i did the same with 7.4 and it worked, but here : 

`checking for pkg-config... /usr/bin/pkg-config`

`configure: error: Cannot find OpenSSL's libraries`

Thanks for help :) 

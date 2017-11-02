# Installing NGINX Dependencies
### the PCRE library – required by NGINX Core and Rewrite modules and provides support for regular expressions:
`$ wget ftp://ftp.csx.cam.ac.uk/pub/software/programming/pcre/pcre-8.41.tar.gz ` <br/>
`$ tar -zxf pcre-8.41.tar.gz` <br/>
`$ cd pcre-8.41` <br/>
`$ ./configure` <br/>
`$ make` <br/>
`$ sudo make install`
### the zlib library – required by NGINX Gzip module for headers compression:
`$ wget http://zlib.net/zlib-1.2.11.tar.gz` <br/>
`$ tar -zxf zlib-1.2.11.tar.gz` <br/>
`$ cd zlib-1.2.11` <br/>
`$ ./configure` <br/>
`$ make` <br/>
`$ sudo make install`
### the OpenSSL library – required by NGINX SSL modules to support the HTTPS protocol:
`$ wget http://www.openssl.org/source/openssl-1.0.2k.tar.gz` <br/>
`$ tar -zxf openssl-1.0.2k.tar.gz` <br/>
`$ cd openssl-1.0.2k` <br/>
`$ ./config` <br/>
`$ make` <br/>
`$ sudo make install`
# nginx source code
## Stable version
`$ wget http://nginx.org/download/nginx-1.12.2.tar.gz` <br/>
`$ tar zxf nginx-1.12.2.tar.gz` <br/>
`$ cd nginx-1.12.2`
## Mainline version
`$ wget http://nginx.org/download/nginx-1.13.5.tar.gz` <br/>
`$ tar zxf nginx-1.13.5.tar.gz` <br/>
`$ cd nginx-1.13.5`
# Build Options
`./configure --sbin-path=/usr/local/nginx/nginx \` <br/>
`--conf-path=/usr/local/nginx/nginx.conf \`<br/>
`--pid-path=/usr/local/nginx/nginx.pid \` <br/>
`--with-pcre=../pcre-8.41 \` <br/>
`--with-zlib=../zlib-1.2.11 \` <br/>
`--with-openssl=../openssl-1.0.2k \` <br/>
`--with-http_ssl_module \` <br/>
`--with-stream \` <br/>
`--with-mail=dynamic`

# Completing the Installation
### Compile and install the build
`$ make` <br/>
`$ sudo make install`
### After the installation is finished, run NGINX Open Source:
`$ sudo service nginx start`
### Verify that NGINX service is running by accessing to
`http://localhost` <br/>
Or using command <br/>
`service nginx status`
# Reference
[Compile nginx from source](https://www.nginx.com/resources/admin-guide/installing-nginx-open-source/) <br/>
 [install from source](https://www.vultr.com/docs/how-to-compile-nginx-from-source-on-ubuntu-16-04)
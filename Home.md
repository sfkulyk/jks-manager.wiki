Java keystore manager
Author: Sergii Kulyk aka Saboteur

Small tool written in GNU shell to manage keystore and truststore files.

* Browse keystore files (both of java keystores .jks and open format .p12) in Linux console.
* Allows to use common commands like delete, rename, view certificate details
* Supports dual-tab view with possibility of copy and compare commands between two keystores in friendly panel mode

Check video demo: https://asciinema.org/a/SORBcJ1hndJ9QluGa5FVnoPHl

Requirements:
**keytool** from java should be available
**openssl** console tool used to import certificate from web site.
standard gnu tools like **grep**

It should work fine under bash, ksh, zsh and possibly all posix shells.
![](https://repository-images.githubusercontent.com/294536148/f3d60080-1599-11eb-9efb-5d0908bb6e74)
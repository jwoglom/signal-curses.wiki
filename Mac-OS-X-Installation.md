```
git clone https://github.com/keycloak/libunix-dbus-java
cd libunix-dbus-java/

brew install libtool autoconf automake 
brew install dos2unix
dos2unix Makefile.am
glibtoolize && aclocal && autoconf && automake --add-missing
./configure --with-jvm=$(/usr/libexec/java_home ) && make && make install
cd ../
brew install dbus pygobject3
brew services start dbus

brew install glib
pip3 install -r requirements.txt
```
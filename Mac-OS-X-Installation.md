```
git clone https://github.com/keycloak/libunix-dbus-java
cd libunix-dbus-java/

brew install libtool autoconf automake 
brew install dos2unix
dos2unix Makefile.am
glibtoolize && aclocal && autoconf && automake --add-missing
./configure --with-jvm=$(/usr/libexec/java_home ) && make && make install
cd ../
ln -s /usr/local/include/libunix-dbus-java/unix-java.h unix-java.h
ln -s /usr/local/lib/libunix_dbus_java.dylib libunix-java.dylib


brew install dbus pygobject3
brew services start dbus

brew install glib
pip3 install -r requirements.txt

# Run this before signal-curses
export DBUS_SESSION_BUS_ADDRESS="unix:path=$(launchctl getenv DBUS_LAUNCHD_SESSION_BUS_SOCKET)"
```
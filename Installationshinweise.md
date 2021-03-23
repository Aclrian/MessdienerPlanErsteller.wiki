### Seit Java 11 gibt es leider keinen direkten Installationsassistenten für Java(FX) mehr:
* Windows und macOS

Stattdessen kann u.a. mit [openJDK-Installationsprogramm](https://adoptopenjdk.net/index.html?variant=openjdk11&jvmVariant=hotspot) installiert werden. Die Optionen OPENJDK 11 und HotSpot sollten schon ausgewählt sein, so dass nur noch auf 'Latest release' geklickt werden muss, um dieses zu installieren.
* Linux (Debian/Ubuntu)

Es sollte ausreichen openjdk-11 zu installieren und die Java-Version in der $PATH System-Variable anzupassen.
Debian: `sudo apt-get install openjdk-11-jdk openjfx` 

* aktueller Hinweis
AdoptOpenJDK wird aktuell in die Eclipse Foundation integriert. [Sollte der obere Link nicht mehr funktionieren.](https://adoptium.net/?variant=openjdk11&jvmVariant=hotspot)
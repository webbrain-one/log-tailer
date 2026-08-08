

Primeros pasos
---------------
Clona este repositorio:

    git clone https://github.com/onlychoice/log-tailer.git

ejecuta

    mvn package # o mvn deploy para desplegar el paquete en el repositorio maven

agrega el paquete al classpath, o usa la siguiente dependencia de maven:

<dependency>
    <groupId>com.netease.util</groupId>
    <artifactId>log-tailer</artifactId>
    <version>1.0.0</version>
</dependency>

usa el siguiente código para iniciar el tailer en un archivo:

```java
Tailer tailer = TailerHelper.createTailer(targetFile, tailListener, 0);
Thread thread = new Thread(tailer);
thread.start();
```

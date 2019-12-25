Use the following definition to use Aspectran in your maven project:

```xml
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-all</artifactId>
  <version>6.6.0-RC2</version>
</dependency>
```

Aspectran can also be used with more low-level jars:
```xml
<!-- To build a daemon application that runs in the background -->
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-daemon</artifactId>
  <version>6.6.0-RC2</version>
</dependency>
```
```xml
<!-- To embed Aspectran in your application -->
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-embed</artifactId>
  <version>6.6.0-RC2</version>
</dependency>
```
```xml
<!-- To provide session clustering via persistence to Redis using Lettuce as a client -->
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-rss-lettuce</artifactId>
  <version>6.6.0-RC2</version>
</dependency>
```
```xml
<!-- To build command-line based applications -->
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-shell</artifactId>
  <version>6.6.0-RC2</version>
</dependency>
```
```xml
<!-- To build command-line based applications that use the feature-rich JLine -->
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-shell-jline</artifactId>
  <version>6.6.0-RC2</version>
</dependency>
```
```xml
<!-- To build a servlet-based web application -->
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-web</artifactId>
  <version>6.6.0-RC2</version>
</dependency>
```
```xml
<!-- To build a web application server with embedded Jetty -->
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-with-jetty</artifactId>
  <version>6.6.0-RC2</version>
</dependency>
```
```xml
<!-- To build MyBatis applications on top of the Aspectran -->
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-with-mybatis</artifactId>
  <version>6.6.0-RC2</version>
</dependency>
```
```xml
<!-- To build a web application server with embedded Undertow -->
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-with-undertow</artifactId>
  <version>6.6.0-RC2</version>
</dependency>
```
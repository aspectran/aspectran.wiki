Basically, to use Aspectran, the following definition including all dependencies can be added to pom.xml.
However, it is recommended to add only the dependency definition suitable for the execution environment of the Aspectran-based application to be built.

```xml
<!-- You can easily include all dependencies, but it is not recommended. -->
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-all</artifactId>
  <version>6.6.9</version>
</dependency>
```

The dependency definition according to the execution environment of Aspectran-based application is as follows.
In general, only one definition that fits the execution environment needs to be added.

To build a daemon application running in the background
```xml
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-daemon</artifactId>
  <version>6.6.9</version>
</dependency>
```

To build a command line application
```xml
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-shell</artifactId>
  <version>6.6.9</version>
</dependency>
```

To build a command line application that uses a feature-rich JLine
```xml
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-shell-jline</artifactId>
  <version>6.6.9</version>
</dependency>
```

To build a servlet-based web application
```xml
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-web</artifactId>
  <version>6.6.9</version>
</dependency>
```

To embed Aspectran in a Java application that is not based on Aspectran
```xml
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-embed</artifactId>
  <version>6.6.9</version>
</dependency>
```

In addition to defining dependencies according to the execution environment as above, 
the dependencies that can be additionally defined are as follows.

To integrate embedded Jetty to build a standalone web application
```xml
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-with-jetty</artifactId>
  <version>6.6.9</version>
</dependency>
```

To integrate Undertow to build a standalone web application
```xml
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-with-undertow</artifactId>
  <version>6.6.9</version>
</dependency>
```

To integrate MyBatis with easy access to relational databases
```xml
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-with-mybatis</artifactId>
  <version>6.6.9</version>
</dependency>
```

To integrate the text template engine FreeMarker
```xml
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-with-freemarker</artifactId>
  <version>6.6.9</version>
</dependency>
```

To integrate the text template engine Pebble
```xml
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-with-freemarker</artifactId>
  <version>6.6.9</version>
</dependency>
```

To use Redis Session Store with Lettuce or support session clustering
```xml
<dependency>
  <groupId>com.aspectran</groupId>
  <artifactId>aspectran-rss-lettuce</artifactId>
  <version>6.6.9</version>
</dependency>
```
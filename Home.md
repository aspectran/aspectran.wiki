![Aspectran Archtecture Diagram](https://aspectran.com/images/info/aspectran_archtecture_diagram.png "Aspectran Archtecture Diagram")

Aspectran is a framework for developing Java applications that can be used to build simple shell applications and large enterprise web applications.

Aspectran consists of the following key features:

* **Support POJO (*Plain Old Java Object*) programming model**  
  The complexity of the framework and the complexity of the detailed technology should not be passed on to developers.
  Developers can implement the functionality in a simple Java class and return the resulting value in a Java base object.
* **Support Inversion of Control (*IoC*)**  
  The framework completes the overall functionality by directly invoking the unit functionality implemented by the developer while controlling the overall flow.
  The framework manages the creation and lifecycle of objects so that developers can focus on business logic.
* **Support Dependency Injection (*DI*)**  
  The framework links modules that depend on each other at runtime.
  It can maintain low coupling between modules and increase code reusability.
* **Support Aspect-Oriented Programming (*AOP*)**  
  The framework combines additional functionality such as transactions, logging, security, and exception handling within the core logic implemented by the developer.
  Developers will be able to code the core and add-ons separately.
* **Support building RESTful Web Services**  
  Aspectran is designed from the ground up to be suitable for implementing REST APIs, eliminating the need for a separate framework or additional libraries.
  Intuitive API implementation allows you to send and receive messages in a consistent format quickly.

Applications developed based on Aspectran support the following execution environments on the JVM:

* Consistent shell interface for command line applications
* Built-in high performance web application server (Undertow, Jetty)
* Daemons running as background processes

Aspectran consists of the following major packages:

* **com.aspectran.core**  
  Package that contains implementations of Aspectran's core features and is the basis for other sub-implements
* **com.aspectran.daemon**  
  Provide daemon services for running Aspectran as a background process on Unix-based or Windows operating systems
* **com.aspectran.embed**  
  Package that provide services for embedding Aspectran instances in other Java applications
* **com.aspectran.rss-lettuce**  
  Add-on package for providing session clustering via persistence to Redis using Lettuce as the client
* **com.aspectran.shell**  
  Package to provide a consistent interactive shell interface on the command line
* **com.aspectran.shell-jline**  
  Package to provide interactive shell interface using feature-rich JLine
* **com.aspectran.web**  
  Package to provide the overall functionality for building web applications
* **com.aspectran.jetty**  
  Add-on package for integrating Jetty
* **com.aspectran.mybatis**  
  Add-on package for integrating MyBatis
* **com.aspectran.undertow**  
  Add-on package for integrating Undertow

## Building

Requirements

* Maven 3.3+ (prefer included maven-wrapper)
* Java 8+

Check out and build:

```sh
git clone git://github.com/aspectran/aspectran.git
cd aspectran
./build rebuild
```

## Running the demo

To run the demo, simply use the following command after having build `Aspectran`

```sh
./build demo
```

## Continuous Integration

* [Travis](https://travis-ci.org/aspectran/aspectran)

## Links

* [Official Website](https://aspectran.com/)
* [Aspectran Demo Site](https://demo.aspectran.com/)
* [Aspectran Demo Site on GAE](https://demo-gae.aspectran.com/)
* [Skylark (Online Text to Speech Web APP)](https://skylark.aspectran.com/)
* [API Reference](https://javadoc.io/doc/com.aspectran/aspectran-all)

## License

Aspectran is Open Source software released under the [Apache 2.0 license](http://www.apache.org/licenses/LICENSE-2.0).

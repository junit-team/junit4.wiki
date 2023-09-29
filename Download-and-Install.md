To download and install JUnit you currently have the following options.
 
# Plain-old JAR

Download the following JARs and add them to your test classpath:

* [`junit.jar`](https://repo1.maven.org/maven2/junit/junit/4.13.2/)
* [`hamcrest-core.jar`](https://repo1.maven.org/maven2/org/hamcrest/hamcrest-core/1.3/)

# Maven

Add a dependency to `junit:junit` in `test` scope.  (Note: 4.13 is the latest stable version as of the latest edit on this page.)

    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.13</version>
      <scope>test</scope>
    </dependency>

# Gradle

See [[Use-with-Gradle]]
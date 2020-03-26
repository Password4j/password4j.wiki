# Installation

Learn how to install properly **Password4j** and integrate it in your project.

## Prerequisites
Password4j runs on **Java 8**, **Java 9**, **Java 10** and **Java 11** by any vendor. You should not find any issue unless you are using a custom homemade JVM.

The minimum supported **Android API** level is 26.

## Setup 
If you are working on a Maven project, you can add the following dependency
```xml
<dependency>
    <groupId>com.password4j</groupId>
    <artifactId>password4j</artifactId>
    <version>{latest version}</version>
</dependency>
```
See on the sidebar of this wiki what is the last stable version on Maven Central.

### Non-Maven projects
If you are not using Maven directly, you can still use the dependency from Maven dependency
#### Gradle
Add to your `build.gradle` module dependencies:
```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.password4j:password4j:{latest version}'
}
```

#### Scala SBT 
Add to the managed dependencies of your `build.sbt` the latest version:
```shell script
libraryDependencies += "com.password4j" % "password4j" % "{latest version}"
```

#### JAR
Or you can download the JAR [here](https://repo1.maven.org/maven2/com/password4j/password4j/) and include it under your classpath.
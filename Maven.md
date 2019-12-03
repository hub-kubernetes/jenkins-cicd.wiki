# Maven

Apache Maven is an open source, standards-based project management framework that simplifies the building, testing, reporting, and packaging of projects. Maven's initial roots were in the Apache Jakarta Alexandria project that took place in early 2000. It was subsequently used in the Apache Turbine project. Like many other Apache projects at that time, the Turbine project had several subprojects, each with its own Ant-based build system. Back then, there was a strong desire for developing a standard way to build projects and to share generated artifacts easily across projects. This desire gave birth to Maven. Maven version 1.0 was released in 2004, followed by version 2.0 in 2005 and version 3.0 in 2010. At the time of writing this book, 3.6.1 is the current version of Maven.

A Typical day of a developer -  

![maven-dev](https://user-images.githubusercontent.com/44743158/70028608-1a2e2e80-15cb-11ea-9fe0-696aa29a1567.png)

How does maven help ? 

* Standardized Directory Structure

Maven provides a standard in the file/folder structure in a project. Maven provides recommendations on where different parts of a project, such as source code, test code, and configuration files, should reside. One example could be that source code is stored inside src/main/java folder.

* Declarative Dependency Management

Maven enables you with a way to declare project dependencies in a separate file - pom.xml. It automatically downloads the dependencies and allows you to use them in your project 

* Plug-ins

There are predefined and custom plugins available to augment and customize maven's functionality. 

* Tools Support

There are multiple tools like IDE, CI, CD tools that allows integration with maven. Few examples are jenkins, eclipse, atom etc. 

* Archetypes

Maven archetypes are predefined project templates that can be used to generate new projects. Projects created using archetypes will contain all of the folders and files needed to get you going.

---

## Maven Installation & Configuration

For our demo, we will setup maven on our build server - 

```
apt-get update && apt-get install -y maven 
``` 

Verify the configuration - 

```
mvn --version
Apache Maven 3.6.0
```

Get help - 

```
mvn -h
```

Lets now take a look at the basic maven setting. On our ubuntu machine maven settings are stored at - 

```
cd /etc/maven

ls -ltra 
ls -ltra
total 32
-rw-r--r--  1 root root  3645 Oct 24  2018 toolchains.xml
-rw-r--r--  1 root root 10211 Oct 24  2018 settings.xml
-rw-r--r--  1 root root   220 Oct 24  2018 m2.conf
drwxr-xr-x  2 root root  4096 Dec  3 06:56 logging
```

The file `settings.xml` contains the element definitions that we can refer to later while building our POM. 

Lets look at them one by one - 

* localRepository - The location where maven store local copies of your dependencies and plugins. The typical location is $HOME/.m2 

* interactiveMode - Maven waits for user input 

* offline - When set to true, this configuration instructs Maven to not connect to network and operate in an offline mode. 

* servers -  This element allows you to specify security credentials, such as the username and password to connect to external servers like github, 

* mirrors - Your organization might have mirrored a public repository on their internal network. The mirror element allows you to force Maven use the internal mirrored repository instead of the public repository.

* proxies - HTTP proxy location 

---

## Maven Dependencies 

How does a typical project look like ? 

![maven-dependencies](https://user-images.githubusercontent.com/44743158/70034360-0c7ea600-15d7-11ea-995c-48c1ea18a7b2.png)

What are the major concerns in this approach ? 

* Who downloads these libraries? 
* How will these libraries be downloaded ?
* Do these dependencies have any sub-dependencies ?
* How to upgrade the libraries? 
* Will sub-dependencies also get upgraded ?
* Compliance issues ?
* Vulnerabilities ? 
* Any tests required for the dependent libraries ?   


Information regarding repositories can be provided in the settings.xml or the pom.xml file.

### How Maven Helps ? 

![maven-dependency2](https://user-images.githubusercontent.com/44743158/70035366-b6126700-15d8-11ea-80af-0e3917282419.png)

Lets take a quick look at a typical setting in POM.xml or setting.xml

```
<?xml version="1.0" encoding="UTF-8" ?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
  .......
      <profiles>
          <profile>
            <id>your_company</id>
            <repositories>
                   <repository>
                     <id>spring_repo</id>
                     <url>http://repo.spring.io/release/</url>
                   </repository>
                   <repository>
                     <id>jboss_repo</id>
                     <url>https://repository.jboss.org/</url>
                   </repository>
            </repositories>
          </profile>
      </profiles>
      <activeProfiles>
      <activeProfile>your_company</activeProfile>
      </activeProfiles>
  .......
```

Maven dependencies are typically archives such as JAR, WAR, enterprise archive (EAR), and ZIP. Each Maven dependency is uniquely identified using the following group, artifact, and version **(GAV)** coordinates:

* groupId - Identifier of the organization or group that is responsible for this project. Typical format is `org.companyname` or `com.companyname`

* artifactId - Identifier of the artifact being generated by the project. This must be unique among the projects using the same `groupId`. Examples include - spring-boot, log4j, spring-boot-tools, myapp etc

* version - Indicates the version number of the project. Examples are - 0.0.1-SNAPSHOT, v1, 0.1 etc

* type - Type of generated package - jar, war, ear 

Using our above definition - a dependency in pom looks like below - 

```
<dependencies>
      <dependency>
             <groupId>org.hibernate</groupId>
             <artifactId>hibernate-tools</artifactId>
             <version>5.4.2.Final</version>
      </dependency>
</dependencies>

```

--- 

## Verify dependencies in a project 

Download/Clone the git repository and switch the directory to `jenkins-cicd/maven_integration_demo/spring-boot-samples/spring-boot-sample-tomcat` 

Verify the POM.xml - 

Note the basedir - 

```
        <properties>
                <main.basedir>${basedir}/../..</main.basedir>
        </properties>

```

Dependencies can be taken from 2 locations - 

1. Locally downloaded on your system 

2. From an external repository using the repo-url 

Execute the command - `mvn dependency:tree`

Your output should look something like - 

```
[INFO] org.springframework.boot:spring-boot-sample-tomcat:jar:1.4.0.BUILD-SNAPSHOT
[INFO] +- org.springframework.boot:spring-boot-starter:jar:1.4.0.BUILD-SNAPSHOT:compile
[INFO] |  +- org.springframework.boot:spring-boot:jar:1.4.0.BUILD-SNAPSHOT:compile
[INFO] |  +- org.springframework.boot:spring-boot-autoconfigure:jar:1.4.0.BUILD-SNAPSHOT:compile
[INFO] |  +- org.springframework.boot:spring-boot-starter-logging:jar:1.4.0.BUILD-SNAPSHOT:compile
[INFO] |  |  +- ch.qos.logback:logback-classic:jar:1.1.7:compile
[INFO] |  |  |  \- ch.qos.logback:logback-core:jar:1.1.7:compile
[INFO] |  |  +- org.slf4j:jcl-over-slf4j:jar:1.7.21:compile
[INFO] |  |  +- org.slf4j:jul-to-slf4j:jar:1.7.21:compile
[INFO] |  |  \- org.slf4j:log4j-over-slf4j:jar:1.7.21:compile
[INFO] |  +- org.springframework:spring-core:jar:4.3.2.BUILD-SNAPSHOT:compile
[INFO] |  \- org.yaml:snakeyaml:jar:1.17:runtime
[INFO] +- org.springframework.boot:spring-boot-starter-tomcat:jar:1.4.0.BUILD-SNAPSHOT:compile
[INFO] |  +- org.apache.tomcat.embed:tomcat-embed-core:jar:8.5.4:compile
[INFO] |  +- org.apache.tomcat.embed:tomcat-embed-el:jar:8.5.4:compile
[INFO] |  \- org.apache.tomcat.embed:tomcat-embed-websocket:jar:8.5.4:compile
[INFO] +- org.springframework:spring-webmvc:jar:4.3.2.BUILD-SNAPSHOT:compile
[INFO] |  +- org.springframework:spring-aop:jar:4.3.2.BUILD-SNAPSHOT:compile
[INFO] |  +- org.springframework:spring-beans:jar:4.3.2.BUILD-SNAPSHOT:compile
[INFO] |  +- org.springframework:spring-context:jar:4.3.2.BUILD-SNAPSHOT:compile
[INFO] |  +- org.springframework:spring-expression:jar:4.3.2.BUILD-SNAPSHOT:compile
[INFO] |  \- org.springframework:spring-web:jar:4.3.2.BUILD-SNAPSHOT:compile
[INFO] \- org.springframework.boot:spring-boot-starter-test:jar:1.4.0.BUILD-SNAPSHOT:test
[INFO]    +- org.springframework.boot:spring-boot-test:jar:1.4.0.BUILD-SNAPSHOT:test
[INFO]    +- org.springframework.boot:spring-boot-test-autoconfigure:jar:1.4.0.BUILD-SNAPSHOT:test
[INFO]    +- com.jayway.jsonpath:json-path:jar:2.2.0:test
[INFO]    |  +- net.minidev:json-smart:jar:2.2.1:test
[INFO]    |  |  \- net.minidev:accessors-smart:jar:1.1:test
[INFO]    |  |     \- org.ow2.asm:asm:jar:5.0.3:test
[INFO]    |  \- org.slf4j:slf4j-api:jar:1.7.21:compile
[INFO]    +- junit:junit:jar:4.12:test
[INFO]    +- org.assertj:assertj-core:jar:2.4.1:test
[INFO]    +- org.mockito:mockito-core:jar:1.10.19:test
[INFO]    |  \- org.objenesis:objenesis:jar:2.1:test
[INFO]    +- org.hamcrest:hamcrest-core:jar:1.3:test

```

--- 

## Maven Lifecycle 

Maven lifecycle is the core feature of Maven which provides a standard to build and distribute your projects. To generate the output of your build, i.e. your jar/war/ear files maven goes through a series of granular steps. These steps are also referred to as goals. 


![maven-goals](https://user-images.githubusercontent.com/44743158/70038043-9f224380-15dd-11ea-8286-4c989d70ec01.png)

Maven goals are granular and typically perform one task. Multiple goals need to be executed in an orderly fashion to perform complex operations such as generating artifacts or documentation.



The **Build Lifecycle** of maven has 3 major lifecycles- 

* **Default** - This lifecycle handles the compiling, packaging, and deployment of a Maven project. The various phases that constitutes the default lifecycle are - 

**validate**: Runs checks to ensure that the project is correct and that all dependencies are downloaded and available.

**compile**: Compiles the source code.

**test**: Runs unit tests using frameworks. This step doesn’t require that the application be packaged.

**package**: Assembles compiled code into a distributable format, such as JAR or WAR.

**install**: Installs the packaged archive into a local repository. The archive is now available for use by any project running on that machine.

**deploy**: Pushes the built archive into a remote repository for use by other teams and team members.

* **clean** - This lifecycle handles the deletion of temporary files and generated artifacts from the target directory.

* **site** - This lifecycle handles the generation of documentation and site generation.
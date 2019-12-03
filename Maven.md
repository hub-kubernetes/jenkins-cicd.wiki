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

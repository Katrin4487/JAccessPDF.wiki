To use this library in your project, you need to add it as a dependency.

# Prerequisites

* This library requires Java 21 or newer.
* The project is licensed under the Apache 2.0 License.

# Add the Dependency

You can add the library from Maven Central (once published) or directly from GitHub Packages.

## Option 1: From Maven Central (Recommended)

Once the library is officially released, it will be available from Maven Central.

### Maven

Add the following dependency to your project's pom.xml:

```xml
<dependency>
    <groupId>de.fkkaiser</groupId>
    <artifactId>api</artifactId>
    <version>1.0.0</version>
</dependency>
```

(Note: We recommend using the api artifact. It provides the high-level SimpleDocumentBuilder and includes the model artifact as a transitive dependency, so you only need to manage this one entry.)

### Gradle

If you are using Gradle, add this to your build.gradle file:

implementation 'de.fkkaiser:api:1.0.0'


## Option 2: From GitHub Packages (For development builds)

If you want to use the latest development builds, you can add the dependency directly from GitHub Packages.

### Maven

Add the repository distribution management to your `pom.xml`. You must replace YOUR_GITHUB_USERNAME and YOUR_REPOSITORY_NAME with your actual GitHub username and repository name.

```xml
<distributionManagement>
   <repository>
     <id>github</id>
     <name>GitHub YOUR_GITHUB_USERNAME Apache Maven Packages</name>
     <url>[https://maven.pkg.github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME](https://maven.pkg.github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME)</url>
   </repository>
</distributionManagement>

<!-- Also add the repository to find dependencies -->
<repositories>
    <repository>
        <id>github</id>
        <name>GitHub YOUR_GITHUB_USERNAME Apache Maven Packages</name>
        <url>[https://maven.pkg.github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME](https://maven.pkg.github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME)</url>
    </repository>
</repositories>
```

Add the dependency (note the version might be a -SNAPSHOT version):

```xml
<dependency>
    <groupId>de.fkkaiser</groupId>
    <artifactId>api</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

**Authentication (Important!)**

GitHub Packages requires authentication. You must create a Personal Access Token (PAT) on GitHub with the read:packages scope.

Then, add a <server> entry to your local ~/.m2/settings.xml file:

<settings>
  <servers>
    <server>
      <id>github</id>
      <username>YOUR_GITHUB_USERNAME</username>
      <password>YOUR_PERSONAL_ACCESS_TOKEN</password>
    </server>
  </servers>
</settings>


# Configure Logging (SLF4J)

This library uses SLF4J (Simple Logging Facade for Java) for all internal logging.

This means the library does not force a specific logging framework on your application. To see the log output, you must provide a compatible logging backend.

If your project doesn't have one, we recommend adding Logback:

<!-- Example: Adding Logback (via Maven) -->
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.5.6</version> <!-- Use a recent version -->
    <scope>runtime</scope>
</dependency>


4. Next Steps

Once the library is added to your project, you are ready to create your first document.

Head over to the [Creating Your First PDF (Hello World)](https://www.google.com/search?q=hello-world.md) guide.
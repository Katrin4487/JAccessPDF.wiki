To use this library in your project, you need to add it as a dependency.

# Prerequisites

* This library requires Java 21 or newer.
* The project is licensed under the Apache 2.0 License.

# Add the Dependency

You can add the library directly from GitHub Packages.

## Maven

Add the GitHub Packages repository to your pom.xml's` <repositories>` section. This tells Maven where to find the package.

```xml
<repositories>
    <repository>
        <id>github</id>
        <name>GitHub Katrin4487 JAccessPDF Packages</name>
        <url>[https://maven.pkg.github.com/Katrin4487/JAccessPDF](https://maven.pkg.github.com/Katrin4487/JAccessPDF)</url>
    </repository>
</repositories>
```

Add the dependency (note the version might be a `-SNAPSHOT` version):

```xml
<dependency>
    <groupId>de.fkkaiser</groupId>
    <artifactId>api</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

Authentication (Important!)

GitHub Packages requires you (the user) to authenticate.

Create a Personal Access Token (PAT) on GitHub with the read:packages scope.

Add a <server> entry to your local `~/.m2/settings.xml` file.

Replace `YOUR_GITHUB_USERNAME` with your own GitHub username and `YOUR_PERSONAL_ACCESS_TOKEN` with your new token.

```xml
<settings>
  <servers>
    <server>
      <id>github</id>
      <username>YOUR_GITHUB_USERNAME</username>
      <password>YOUR_PERSONAL_ACCESS_TOKEN</password>
    </server>
  </servers>
</settings>
```

# Configure Logging (SLF4J)

This library uses SLF4J (Simple Logging Facade for Java) for all internal logging.

This means the library does not force a specific logging framework on your application. To see the log output, you must provide a compatible logging backend.

# Next Steps

Once the library is added to your project, you are ready to create your first document.

Head over to the [Creating Your First PDF (Hello World)](https://github.com/Katrin4487/JAccessPDF/wiki/create-first-pdf) guide.
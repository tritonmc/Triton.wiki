Thanks for choosing Triton.
We have an API, so you can integrate it on your plugins on any message, even if it's not supported by the plugin at the moment.

## Adding Triton to your Project

The recommended way to use Triton's API is through the Gradle/Maven artifact.
Note that the Maven repository mentioned below is only available since
Triton v3.11.2.

### Gradle (Groovy)

Firstly, add the following repository to your project:

```groovy
repositories {
    maven {
        url "https://repo.diogotc.com/releases"
    }
}
```

Then, you should be able to add the Triton API dependency.
Make sure to NOT shade it into your plugin by using `compileOnly`.

```groovy
dependencies {
    // change the version to whatever the latest one is
    compileOnly "com.rexcantor64.triton:triton-api:3.11.2"
}
```

### Maven

Firstly, add the following repository to your project:

```xml
<repository>
  <id>diogotc-repository-releases</id>
  <name>Diogo Correia's Releases Repository</name>
  <url>https://repo.diogotc.com/releases</url>
</repository>
```

Then, you should be able to add the Triton API dependency.
Make sure to NOT shade it into your plugin by setting the appropriate `scope`.

```xml
<dependency>
  <groupId>com.rexcantor64.triton</groupId>
  <artifactId>triton-api</artifactId>
  <!-- change the version to whatever the latest one is -->
  <version>3.11.2</version>
  <scope>provided</scope>
</dependency>
```
</details>

## Alternative Downloads

For older versions, a Maven repository might not be available.
You may try [JitPack](https://jitpack.io/#Rexcantor/Triton) for some versions.

Alternatively, feel free to download the API jar and add it manually:

1. **Download the right API version**  
 It's important to have the same version of the plugin installed on the server, so you don't miss any features or try to use some you don't have yet.  
 Choose the right version from the list on the bottom of this page.

2. **Add it as a dependency on your IDE**  
 The second step is to add it as your dependency on your IDE. The steps are different for each IDE, but I'll leave a list here to the wiki of the most famous ones.

 * [Eclipse](https://stackoverflow.com/questions/3280353/how-to-import-a-jar-in-eclipse)
 * [NetBeans](https://stackoverflow.com/questions/4879903/how-to-add-a-jar-in-netbeans)
 * [IntelliJ IDEA](https://stackoverflow.com/questions/1051640/correct-way-to-add-external-jars-lib-jar-to-an-intellij-idea-project)

**Old API Versions Download:**

For 3.0.0 and up, check the [releases tab](https://github.com/tritonmc/triton/releases) and the aforementioned Maven repositories.

* [2.6.0 to 2.6.4](https://cdn.rexcantor64.com/triton/api/TritonAPI-v2.6.0.jar)
* [2.5.0 and 2.5.1](https://cdn.rexcantor64.com/triton/api/TritonAPI-v2.5.0.jar)
* [2.4.0 to 2.4.3](https://cdn.rexcantor64.com/triton/api/TritonAPI-v2.4.0.jar)
* [2.3.0](https://cdn.rexcantor64.com/triton/api/TritonAPI-v2.3.0.jar)
* [2.0.0 to 2.2.1](https://cdn.rexcantor64.com/triton/api/TritonAPI-v2.0.0.jar)
* [1.4.0](https://cdn.rexcantor64.com/triton/api/TritonAPI-v1.4.0.jar)
* [1.3.0 to 1.3.2](https://cdn.rexcantor64.com/triton/api/TritonAPI-v1.3.0.jar)
* [1.0.0 to 1.2.1](https://cdn.rexcantor64.com/triton/api/TritonAPI-v1.0.0.jar)
* [0.5.0 to 0.6.6](https://cdn.rexcantor64.com/triton/api/MultiLanguageAPI-v0.5.0.jar)
* [0.4.0](https://cdn.rexcantor64.com/triton/api/MultiLanguageAPI-v0.4.0.jar)
* [0.2.3 to 0.3.3](https://cdn.rexcantor64.com/triton/api/MultiLanguageAPI-v0.2.3.jar)
* [0.2.2 and 0.2.2b](https://cdn.rexcantor64.com/triton/api/MultiLanguageAPI-v0.2.2.jar)
* [0.2.1 and 0.2.1b](https://cdn.rexcantor64.com/triton/api/MultiLanguageAPI-v0.2.1.jar)
* [0.2.0](https://cdn.rexcantor64.com/triton/api/MultiLanguageAPI-v0.2.0.jar)
* [0.1.2 to 0.1.4](https://cdn.rexcantor64.com/triton/api/MultiLanguageAPI-v0.1.2.jar)
* [0.1.1](https://cdn.rexcantor64.com/triton/api/MultiLanguageAPI-v0.1.1.jar)
* [0.1.0](https://cdn.rexcantor64.com/triton/api/MultiLanguageAPI-v0.1.0.jar)
* [0.0.5 (and lower)](https://cdn.rexcantor64.com/triton/api/MultiLanguageAPI-v0.0.5.jar)
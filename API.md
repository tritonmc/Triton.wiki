Thanks for choosing MLP.
We have an API, so you can integrate it on your plugins on any message, even if it's not supported by the plugin at the moment.

Here are some steps to setup the API correctly:

1. **Download the right API version**  
 It's important to have the same version of the plugin installed on the server, so you don't miss any features or try to use some you don't have yet.  
 Choose the right version from the list on the bottom of this page.

2. **Add it as a dependency on your IDE**  
 The second step is to add it as your dependency on your IDE. The steps are different for each IDE, but I'll leave a list here to the wiki of the most famous ones.

 * [Eclipse](http://stackoverflow.com/questions/3280353/how-to-import-a-jar-in-eclipse)
 * [NetBeans](http://stackoverflow.com/questions/4879903/how-to-add-a-jar-in-netbeans)
 * [IntelliJ IDEA](https://stackoverflow.com/questions/1051640/correct-way-to-add-external-jars-lib-jar-to-an-intellij-idea-project)

3. **Hook into MLP**  
 To do this, you can use `MultiLanguagePlugin.get()`, which will return the MLP plugin instance. You can get almost anything with it. Take a look at the sidebar on your right to navigate through the API.

**Old API Versions Download:**

* [0.5.0 to 0.5.6](http://rexcantor64.com/multilanguageplugin/api/MultiLanguageAPI-v0.5.0.jar)
* [0.4.0](http://rexcantor64.com/multilanguageplugin/api/MultiLanguageAPI-v0.4.0.jar)
* [0.2.3 to 0.3.3](http://cdn.clout-team.com/rexcantor64/multilanguageplugin/api/MultiLanguageAPI-v0.2.3.jar)
* [0.2.2 and 0.2.2b](http://cdn.clout-team.com/rexcantor64/multilanguageplugin/api/MultiLanguageAPI-v0.2.2.jar)
* [0.2.1 and 0.2.1b](http://cdn.clout-team.com/rexcantor64/multilanguageplugin/api/MultiLanguageAPI-v0.2.1.jar)
* [0.2.0](http://cdn.clout-team.com/rexcantor64/multilanguageplugin/api/MultiLanguageAPI-v0.2.0.jar)
* [0.1.2 to 0.1.4](http://cdn.clout-team.com/rexcantor64/multilanguageplugin/api/MultiLanguageAPI-v0.1.2.jar)
* [0.1.1](http://cdn.clout-team.com/rexcantor64/multilanguageplugin/api/MultiLanguageAPI-v0.1.1.jar)
* [0.1.0](http://cdn.clout-team.com/rexcantor64/multilanguageplugin/api/MultiLanguageAPI-v0.1.0.jar)
* [0.0.5 (and lower)](http://cdn.clout-team.com/rexcantor64/multilanguageplugin/api/MultiLanguageAPI-v0.0.5.jar)
[JRebel](http://zeroturnaround.com/software/jrebel/) allows instant code re-deploy for running Java apps. As DHIS 2 has a substantial compile-and-startup time, this is obviously useful for backend (Java) development.

Due to the nested multi-module structure of the application, however, JRebel is not straightforward to set up with DHIS 2. This is a small tutorial which aims to give an idea of how to set up a basic development environment for DHIS 2 using JRebel, Maven and embedded Jetty. 

That is, this can surely be done for other servlet containers (e.g. Tomcat) too, but we focus on `mvn jetty:run` for simplicity.

### What you need

* The dhis2-core source code
* A Linux/Unix/macOS environment (we don't cover Windows) 
* A JRebel license (for evaluation get a [trial](https://zeroturnaround.com/software/jrebel/trial/) or use [myJrebel](https://my.jrebel.com/) (only personal use!)

## Steps
### Generate rebel.xml files

In order for JRebel to interoperate with a maven module a `rebel.xml` file is needed. Creating these manually is tedious, so we generate them.

DHIS 2 is set up with the `rebel-maven-plugin` which takes care of this for us. 
You can run it manually on a module in DHIS 2 like so:
```
mvn rebel:generate
```

This quickly gets tedious to do for each module, though. Running the build with the `-Pdev` flag takes care of running the rebel plugin for you:
```
mvn install -Pdev
```
Make sure you do this for the web modules too, so starting from the `dhis-2` directory:
```
mvn intstall -Pdev && cd dhis-web && mvn install -Pdev
```
You can validate that file exists by looking for `/target/classes/rebel.xml` in any of the modules.



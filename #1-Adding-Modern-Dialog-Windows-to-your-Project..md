## Downloading and installing MDW
Firstly, [download](https://github.com/GregorGott/Modern-Dialog-Windows/releases/) the MDW jar file.
After that, it is recommended to copy the file to a findable place e.g. user-home/javalibs/ or directly into the project
folder.

## Adding MDW to Marven
Afterwards, you need to run the following command in the terminal in you project folder:

    mvn install:install-file -Dfile=path/to/MDialogWindows-{version}.jar -DgroupId=com.gregorgott -DartifactId=mdialogwindows -Dversion={version} -Dpackaging=jar

Following, the library can be added to the pom.xml file as follows:

```xml
<dependency>
        <groupId>com.gregorgott</groupId>
        <artifactId>mdialogwindows</artifactId>
        <version>{version}</version>
</dependency>
```

The _{version}_ needs to be changed to the downloaded version (e.g. 1.1.0).

Afterwards, you need to add MDW to your `module-info.java` file. This file could look like this:

```java
module com.company.project {
    requires javafx.controls;
    requires javafx.fxml;
    requires javafx.web;
    requires com.gregorgott.mdialogwindows; // add MDW and leave space underneath
    

    opens com.company.project to javafx.fxml;
    exports com.company.project;
}
```

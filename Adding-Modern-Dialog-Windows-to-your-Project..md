## Downloading and installing MDW
Firstly, download the MDW jar file (the download is in the beta phase not available, if you want to use it anyway, download the source code and compile the pom.xml file). After that, it is recommended to copy the file to a findable place (e.g. user-home/javalibs/ or directly into the project folder).

## Adding MDW to Marven
Afterwards, you need to run the following command in the terminal in you project folder:

    mvn install:install-file -Dfile=path/to/MDialogWindows-{version}.jar -DgroupId=com.gregorgott -DartifactId=mdialogwindows -Dversion={version} -Dpackaging=jar

Following, the library can be added to the pom.xml file as follows:

    <dependency>
        <groupId>com.gregorgott</groupId>
        <artifactId>mdialogwindows</artifactId>
        <version>{version}</version>
    </dependency>

The _{version}_ needs to be changed to the downloaded version (e.g. 0.0.5).
And now you can use MDW in your project.
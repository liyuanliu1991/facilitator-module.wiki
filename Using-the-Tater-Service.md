# Introduction
`__****

# Setting up and running the project in an IDE

## Eclipse

**1. Clone the Git repository beforehand**

Get the address of the repository from the facilitator-module page on GitHub. From a terminal window (or using the Git front-end software of your choice), `git clone` the repository to the directory of your choice. Note that it isn't necessary to create a root directory for the project because cloning will create one for you named "facilitator-module".

**2. Import the project as an existing Maven project**

With Eclipse installed and open, select Import from the File menu. From the list that appears, expand the Maven category and select "Existing Maven Projects". Then, click Next.

In the Root Directory field, "Browse..." for or type the path of the project's root directory. This path will terminate at the "facilitator-module" directory. Once you've done so, the project's pom.xml file will appear in the Projects listing with the package name "dsd.cherry.tater" appearing next to it. Make sure it is selected and click Finish.

Wait while the project is imported. It may take a moment. The project will be opened although you may need to expand the icons on the left to view its contents.

**3. Set up a Maven goal to run the project from Eclipse**

With the project open, select "Run Configurations..." from the Run drop-down menu.

In the dialogue that appears, you can either double-click "Maven Build" from the left-hand menu or right-click it and select New. This will create a new, blank build configuration for Maven.

Fill in the Base Directory field with the root directory of the project (where the pom.xml file is located) by clicking "Browse Workspace...". Select the root "tater" directory and click OK.

In the Goals field, type "tomcat7:run" without the quotes.

Give the configuration a sensible name at the top, such as "tomcat7 run" and click Apply to save your changes. Then, verify that the configuration works correctly by clicking Run.

You may get an error, "No compiler is provided in this environment. Perhaps you are running on a JRE rather than a JDK?" If this happens, close the "Run Configurations" dialogue and select Preferences from the Window drop-down menu. Navigate to Java > Installed JREs in the left-hand pane and make sure a JDK is installed (you will need Java 8, aka 1.8). You may need to install it on your system before continuing. Once installed or if it is already installed, click "Search..." and locate it in your file system.

When it appears in the list, ensure that it is selected as the default and click OK.

Right-click on the project in Package Explorer and navigate to Maven > "Update Project...".（sometimes i add dependency to pom.xml, Maven doesn't download for me, maybe Update Project is useful) Make sure tater is selected and click OK. Then, try executing the run configuration you created earlier again. It should execute successfully. On the first run, Maven will download for the first time the dependencies needed by the project. This may take a few moments.

If the last line in the Console output is `INFO: Starting ProtocolHandler ["http-bio-7473"]`, this means the project is running locally on port 7473. Verify that the service is running by using a web browser to try the URL `localhost:7473/test/hello`. If everything went well, Tater will respond with, "Tater, the Facilitating Potato, is alive and says hello".

Note that only one service may be running on any given port at a time. For this reason, any other instances of Tater on port 7473 running on the same system must be terminated before a new instance can be run. In the unlikely event that some other service other than Tater is already on port 7473, it must be terminated or you must select a different port for Tater to use.


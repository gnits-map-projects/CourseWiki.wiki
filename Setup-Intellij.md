We will be using IntelliJ as IDE during the course.     
(There are other options like Eclipse and JetBeans)

### Installation

Follow the instructions in the [tools installation](https://github.com/gnits-map-projects/CourseWiki/wiki/Installing-Tools) Wiki

### Install Scala plugin

You need to install the Scala plugin in IntelliJ
1. Start IntelliJ
2. Select "Configure" -> "Plugins"
3. Select "Install JetBrain plugin"
4. Search for and install "Scala" plugin
5. Once installed, restart IntelliJ

### Running Project from Command Line

To clone and test the Play Framework Start Project do the following

````
1. Open Terminal app
2. Go to your home folder (or any other folder you like to keep you projects) `cd <my_work_folder>`
3. `git clone https://github.com/playframework/play-java-starter-example.git`
4. `cd play-java-starter-example`
5. `ls` (look around the folders)
6. You probably need to make the `sbt` script executable, run the following commands
````
chmod a+x sbt
chmod a+x ./sbt-dist/bin/sbt
````
7. Compile and run the project 
````
./sbt compile
./sbt run
```` 
This will take a very long time the first time while downloading all dependencies (30-60 minutes)
8. open http://localhost:9000 in Safari

## Open sample project in Intellij

**NOTE! Make sure you are using the the same folder in the terminal (to run activator commands) and in the editor! **

````
1. Open Intellij
2. Select import project
3. Pick the root folder of your cloned repository and Open
4. Pick "Import project from external model" and select "SBT" and next (if you do not see SBT option you need to install the Intellij Scala plugin).
5. Accept suggestions and continue
6. Make sure you select Java 1.8 as you SDK (if the dropdown is empty click the button and select the home folder of your Java installation)

Some magic stuff will happen and hopefully you will be able to import the project.

You only need to do the import once. Now you can close and open you project directly from Intellij.

````

### Create new Project in Intellij

* `Create New Project`
* `Scala` -> `Activator` (will download available templates). If you do not see this option, please install Intellij Scala plugin.
* Select `Play Java Seed` (feel free to explore other templates, great way to learn)
* Chose location and name of project
* Project SDK `1.8` (requires that you configured Intellij SDKs before)
* Project will be created and dependencies will be downloaded (may take some time)

### Configure Module 
* Select Root folder -> Right click -> Select `Open Module Setting`
* Configure source and test folders, excluded folders (folder you do not want to see)
* Mark `.idea` and select `Excluded` (turns red)

### Hide Excluded folders
* Select `Project` tab -> right click -> Uncheck `Show Exclude Files`

### Understand Play Project structure
Visit the play homepage
https://www.playframework.com/documentation/2.5.x/Anatomy
￼
### Compile, Test and Run
* Open Termanal App
* Type `activator compile`
* Type `activator test`
* Type `activator run`
* Open `http://localhost:9000/` in your web browser (Play compiles the code when you load it the first time)
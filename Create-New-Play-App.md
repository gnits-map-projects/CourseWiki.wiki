The link below described different ways of getting creating your first Play app
https://www.playframework.com/download

This wiki described how to create, compile and run your Play app from:
* The command line (in Terminal app)
* Inside IntelliJ

### Run project from Command Line

1. Either clone and directly download the the template project from the link above
2. Copy the downloaded folder from the Downloads folder to your work directly
3. Open Terminal app
4. Change folder to you work directly `cd <my_home_folder>/play-java-starter-example`
5. Type `ls` to look around in the folder
6. You probably need to make the `sbt` script executable, run the following commands in your terminal
````
chmod a+x sbt
chmod a+x ./sbt-dist/bin/sbt
````
7. Compile and run the project 
````
./sbt compile
./sbt run
```` 
This will take a very long time the first time while downloading all dependencies (unto 30-60 minutes)       
8. Open Safari web browser and type `http://localhost:9000`

### Run project in IntelliJ

1. Either clone and directly download the the template project from the link above
2. Open IntelliJ
3. Select import project
4. Pick the root folder of your cloned repository and Open
5. Pick "Import project from external model" and select "SBT" and next (if you do not see SBT option you need to install the IntelliJ Scala plugin).
6. Accept suggestions and continue
7. Make sure you select Java 1.8 as you SDK (if the dropdown is empty click the button and select the home folder of your Java installation)
8. Some magic stuff will happen and you project will be imported (will take several minutes)
9. IntelliJ will continue downloading additional dependencies the first time, please wait
10. Once download is done, select "SBT" tab on right side, expand "root" and double click the "compile" option (this will do the same as running `./sbt compile` from the Terminal app)
11. Double click on "run" to start your app
12. Open Safari web browser and type `http://localhost:9000`

You only need to do the import once. Now you can close and open you project directly from IntelliJ.

### Configure Module

Configure your module to hide file your do not need to see or edit.

* Select "Root folder" -> Right click -> Select "Open Module Setting"
* Configure source and test folders, excluded folders (folder you do not want to see)
* Mark ".idea" and select "Excluded" (turns red)

### Hide Excluded folders
* Select "Project" tab -> right click -> Uncheck "Show Exclude Files"

### Understand Play Project structure

Visit the play homepage
https://www.playframework.com/documentation/2.5.x/Anatomy
￼
### Compile, Test and Run

From the command in Terminal app:
* Open Termanal App
* `./sbt compile`
* `./sbt test`
* `./sbt run`
* Open `http://localhost:9000/` in your web browser

You can do the same things from inside IntelliJ by using the "SBT" tab on the right side
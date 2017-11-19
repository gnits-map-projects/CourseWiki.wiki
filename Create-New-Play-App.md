The link below described different ways of getting creating your first Play app
https://www.playframework.com/download

This section described how to create, compile and run your Play app from:
* The Command line
* Inside IntelliJ



The easiest way is probably:
1. Download the `Play Java Starter Example` (from the link above)—
2. Copy the downloaded folder from the `Downloads` folder to your work directly
3. Open Terminal app
4. Change folder to you work directly `cd <my_home_folder>/play-java-seed`
5. You may need to make the `sbt` script executable, run the following commands
````
chmod a+x sbt
chmod a+x ./sbt-dist/bin/sbt
````
6. Compile and run the project 
````
./sbt compile
./sbt run
```` 
This will take a very long time the first time while downloading all dependencies (30-60 minutes)


### Running Project from Command Line

1. Either clone and directly download the the template project from the link above
2. Copy the downloaded folder from the `Downloads` folder to your work directly
3. Open Terminal app
4. Change folder to you work directly `cd <my_home_folder>/play-java-starter-example`
5. `ls` to look around in the folder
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
8. Open Safari web browser and type `http://localhost:9000`
This will take a very long time the first time while downloading all dependencies (30-60 minutes)

### Open sample project in IntelliJ

1. Either clone and directly download the the template project from the link above
2. Open IntelliJ
3. Select import project
4. Pick the root folder of your cloned repository and Open
5. Pick "Import project from external model" and select "SBT" and next (if you do not see SBT option you need to install the IntelliJ Scala plugin).
6. Accept suggestions and continue
7. Make sure you select Java 1.8 as you SDK (if the dropdown is empty click the button and select the home folder of your Java installation)
8. Some magic stuff will happen and you project will be imported (will take several minutes)
9. XXXX

You only need to do the import once. Now you can close and open you project directly from IntelliJ.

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
* XXXX
* YYYY
* ZZZZ
* Open `http://localhost:9000/` in your web browser (Play compiles the code when you load it the first time)
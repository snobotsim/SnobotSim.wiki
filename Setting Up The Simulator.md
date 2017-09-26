There are many options for how you can set up the simulator.  The following examples are listed in the recommended order, increasing in complexity.  If you ares using C++ instead of java, check out the [C++ Setup Guide](CppGuide)

# Option 1 - Eclipse Project Dependency
* Easiest to set up if you are using Eclipse as your development IDE
* Requires no change to your robot's project

## Installation instfuctions:
1. Download the [Quickstart](https://github.com/pjreiniger/SnobotSim/tree/master/scripts) zip file
1. Import the project into eclipse
    1. Right click on with whitespace in the "Package Explorer" and select "Import..." -> "Existing project into workspace"
    1. Navigate to where you unzipped the quickstart
1. Add a project dependency to the simulator for your robot project
    1. Right click on the simulator project you just imported, and go to "Build Path"->"Configure Build Path"
    1. On the "Project" tab of the popup, click "Add" and select the checkbox for your robot project
1. Setup the configuration file
    1. In the simulator project there is a "user_config" folder with a "simulator_config.properties"
    1. Update the "robot_class" property to point to your fully qualified robot class name
1. Run the simulator
    1. Right clicking on the simulator project, and selecting "Run As..." -> "Java Application"
    2. Search for and select com.snobot.simulator.Main
1. The simulator should start up, and you should see the components that make up your robot

# Option 2 - Gradle
* Best choice if you are using GradleRIO (Highly Recommend!)
* Does not require a second project be created/copied
* Allows you to keep your code, unit test, and simulation code all in one spot
* Does require updates to your build.gradle script

See Team 174's [Example](https://github.com/ArcticWarriors/snobot-2017/blob/simulator_improvments/RobotCode/snobot2017/build.gradle) for a detailed implementation.  Below are the key items that need to be added to your script
* Add Maven URL to the simulator repository 
```
repositories {
    mavenCentral()

    maven {
        url "http://raw.githubusercontent.com/pjreiniger/maven_repo/master/"
    }
}
```
* Add simulator dependencies
```
    testCompile    'com.snobot.simulator:snobot_sim_gui:+:all'
    testRuntime    'com.snobot.simulator:snobot_sim_java:+:uber_native-linux'
    testRuntime    'com.snobot.simulator:snobot_sim_java:+:uber_native-windows'
```
* Build your project
* Run the simulator
    1. Right clicking on the simulator project, and selecting "Run As..." -> "Java Application"
    1. Search for and select com.snobot.simulator.Main
    1. Note: I have personally found it easier to copy the Main class from the [simulator repo](https://github.com/pjreiniger/SnobotSim/blob/cleanup/snobot_sim_gui/snobot_sim/com/snobot/simulator/Main.java) so that you have multiple run configurations for the project
* The simulator should start up, and you should see the components that make up your robot


# Option 3: Plugin
* This requires the most manual (or scripted) steps in order to run the simulator
* Requires the simulator application be downloaded to your computer
* Requires you to build your robot code into a library, and have that jar file get dumped into the plugin directory of the simulator
* This is the best way to do C++ simulation
1. Download the standalone application from [here](https://github.com/pjreiniger/maven_repo/tree/master/com/snobot/simulator/snobot_sim_gui_application/0.2)
1. Build your robot code into a jar (you are on your own for this one.  You can use a script like gradle or ant, or use eclipse "export->java->jar"
1. Place the jar into the simulators plugin folder
1. Run the simulator script in <application_folder>/bin/snobot_sim_gui.bat (or snobot_sim_gui on Unix systems)
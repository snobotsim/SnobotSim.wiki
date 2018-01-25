There are many options for how you can set up the simulator.  The following examples are listed in the recommended order, increasing in complexity.  If you ares using C++ instead of java, check out the [C++ Setup Guide](CppGuide)

# Option 1 - GradleRIO
* Does not require a second project be created/copied
* Allows you to keep your code, unit test, and simulation code all in one spot
* Requires updates to your build.gradle script past what is necessary for basic GradleRIO setup
* FRC 174 plans on using this, so you can always check up with [what we are doing](https://github.com/ArcticWarriors/snobot-2018/blob/master/RobotCode/snobot2018/build.gradle)

1. Add the SnobotSimulatorPlugin to your script
```
plugins {
    id "java"
    id "jaci.openrio.gradle.GradleRIO" version "2018.01.07"// Should point to the at https://login.gradle.org/plugin/jaci.openrio.gradle.GradleRIO
    id "com.snobot.simulator.plugin.SnobotSimulatorPlugin" version "2018.01.01" // Should point to the latest version at https://login.gradle.org/plugin/com.snobot.simulator.plugin.SnobotSimulatorPlugin
}
```

2. (Optional) Override the simulator version.
```

snobotSimVersions {
    // Check the the project releases for the latest release.
    // This wiki not always be in sync with the latest and greatest
    // https://github.com/pjreiniger/SnobotSim/releases
    snobotSimVersion = "0.7.0"
}
```

3. Add a `test` dependecy for the simulator
```
dependencies {

    compile wpilib()
    
    testCompile snobotSimCompile()
    testCompile snobotSimJavaCompile()
}
```

4. Add this line (which the plugin should probably do, but I am pretty unexperienced with groovy/gradle) to allow the joystick simulation to work
```
// SnobotSim
build.dependsOn snobotSimUnzipNativeTools
```

5. (Eclipse, first time only) Run the simulator by right clicking on your project -> "Run As" -> "Java Application" -> Search for `com.snobot.simulator`
    * This will run the example robot so you can play around with the simulator.  Follow the next step to adjust it to run your robots code

6. Update the recently created file `<project_dir>/simulator_config/simulator_config.properties`, and change the `robot_class` to reflect the fully qualified class name of your robot. 
**NOTE:** The `simulator_config` directory does not come as part of the plugin.  It requires running the simulator once, at which point it gets auto-generated

# Option 2 - Eclipse Project Dependency
* Easiest to set up if you are using Eclipse as your development IDE
* Requires no change to your robot's project

## Installation instuctions:
1. Download the [Quickstart](https://github.com/pjreiniger/maven_repo/tree/master/com/snobot/simulator/snobot_sim_gui_eclipse_boilerplate) zip file.  Go into the newset folder and grab the latest version of `snobot_sim_gui_eclipse_boilerplate-<version>.zip`, and unzip it somewhere onto your computer.
1. Import the project into eclipse
    1. Right click on with whitespace in the "Package Explorer" and select "Import..." -> "Existing project into workspace"
    1. Navigate to where you unzipped the quickstart
1. Add a project dependency to the simulator for your robot project
    1. Right click on the simulator project you just imported, and go to "Build Path"->"Configure Build Path"
    1. On the "Project" tab of the popup, click "Add" and select the checkbox for your robot project
1. Setup the configuration file
    1. In the simulator project there is a "simulator_config" folder with a "simulator_config.properties"
    1. Update the "robot_class" property to point to your fully qualified robot class name
1. Run the simulator
    1. Right clicking on the simulator project, and selecting "Run As..." -> "Java Application"
    2. Search for and select com.snobot.simulator.Main
1. The simulator should start up, and you should see the components that make up your robot

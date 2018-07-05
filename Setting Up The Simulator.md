There are many options for how you can set up the simulator.  The following examples are listed in the recommended order, increasing in complexity.  If you ares using C++ instead of java, check out the [C++ Setup Guide](CppGuide)

# GradleRIO
* Does not require a second project be created/copied
* Allows you to keep your code, unit test, and simulation code all in one spot
* Requires updates to your build.gradle script past what is necessary for basic GradleRIO setup
* FRC 174 plans on using this, so you can always check up with [what we are doing](https://github.com/ArcticWarriors/snobot-2018/blob/master/RobotCode/snobot2018/build.gradle)

1. Add the SnobotSimulatorPlugin to your script
```
plugins {
    id "java"
    id "jaci.openrio.gradle.GradleRIO" version "2018.03.06"// Should point to the at https://login.gradle.org/plugin/jaci.openrio.gradle.GradleRIO
    id "com.snobot.simulator.plugin.SnobotSimulatorPlugin" version "2018-1.0.0" // Should point to the latest version at https://login.gradle.org/plugin/com.snobot.simulator.plugin.SnobotSimulatorPlugin
}
```

2. (Optional) Override the simulator version.
```

snobotSimVersions {
    // Check the the project releases for the latest release.
    // This wiki not always be in sync with the latest and greatest
    // https://github.com/pjreiniger/SnobotSim/releases
    snobotSimVersion = "2018-1.0.1"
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

4. Run the simulator by executing the task `runSnobotSim`.  IDE's like eclipse and intellij can do this, but you can always do it on the command line using `gradlew runSnobotSim`
    1. You should be able to trick eclipse into running it as a standard project as well.  If you use gradle to generate the .project and .classpath files by running `gradlew eclipse`, you should be able to run your project as a java application.  The first time you do this, you might need to specify a "Main Class"; you can search for `com.snobot.simulator` to find the simulator launcher.

5. Update the recently created file `<project_dir>/simulator_config/simulator_config.properties`, and change the `robot_class` to reflect the fully qualified class name of your robot. 
**NOTE:** The `simulator_config` directory does not come as part of the plugin.  It requires running the simulator once, at which point it gets auto-generated

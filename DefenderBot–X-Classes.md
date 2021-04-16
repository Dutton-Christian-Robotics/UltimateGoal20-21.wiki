The basic functionality of the robot is contained in the classes whose names begin with "DefenderBot." This code is designed to be reusable:
* allowing development and competition bots in one season to share a common code base
* identifying core functionality that can be shared across seasons

These classes are declared as "abstract" in Java so that they need to be subclassed in order to be used.

## DefenderBot
This class is the glue that holds everything together, simplifying the process of making a functional robot.
* The constructor for the class holds on to copies of the hardware map and telemetry for use within the robot's code.
* The constructor is called with the class object for a specific configuration class file. Using reflection, the robot actually instantiates an instance of the configuration class.
* This class has an "addSystem" method that uses reflection to add specific subsystems to the robot. These systems are stored in a list but are usually called through specific named properties.
* The class has a "sleep" convenience method that wraps Thread.sleep in a try/catch block. This method can be called from subsystems. For reference, OpModes have access to a "sleep" method that can be called directly, but this isn't available within separate classes. Without a convenience function like this, you would nee a try/catch block every time you wrote a sleep command.
* Presuming that all robots will have drivetrains, this class also has "drive" and "stopDriving" methods that don't themselves do anything but instead pass-through the call to the drivetrain system. This allows commands of the form "bot.drive(1, 0, 0)" instead of "bot.drivetrain.drive(1,0,0)"
The basic functionality of the robot is contained in the classes whose names begin with "DefenderBot". This code is designed to be reusable:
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

## DefenderBotConfiguration
This class exists to create functionality for easy configuration of the robot. Originally the plan was to use Java's built-in Properties feature, but this turned out to be more difficult because of challenges reading text files within opmodes.
* An abstract class, it includes properties for the names of the four motors that are part of the drivetrain.
* Its constructor creates a hash table by using Java's reflection API to get a list of the properties defined in the class. The names of those properties become the keys in the hash, and a Java Field object is saved as the value of the hash.
* The class then declares multiple "get" methods that takes a configuration property string name, accesses the Field object stored in the hash, and then casting the result to the desired type.

## DefenderBotSystem
This is a key abstract class that anchors all the specific functionality for the bot. By declaring this parent class, all subsystems have easy access to shared resources. Methods in the DefenderBot class simplify adding systems, boiling it down to specifying a class object for the desired system; the bot class takes care of "wiring" everything together.
* Systems have access to a bot object, the hardware map from the OpMode, and the configuration object.
* If a subsystem wants to implement logging, this abstract class has flags that can be used to control if logging is on or off.
* The class has two "sleep" methods that simplify sleeping in subsystems. Both rely on the "sleep" method in DefenderBot. One version is called with a long, as usual. The other accepts a string which is used to retrieve a long from the configuration object.
* The class has convenience methods for returning configuration information in particular types.

## DefenderBotDrivetrain
At the moment, this is the only type of system that also has an abstract parent class (apart from the DefenderBotSystem class). Currently this intermediate class is something of a placeholder and doesn't add specific functionality.
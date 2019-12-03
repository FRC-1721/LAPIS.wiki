To communicate between ROS and the RIO, we use pynetworktables, an implementation of networktables in python. 
Networktables is a method of communicating data over the network, and it indeed works like a table or dict,
There are several default tables created by the RIO upon startup, notibly, SmartDashboard, witch is the table that
the driverstation subscribes to. ROS uses the networktable /ROS, and any data can be found under this table.
Since the RIO must be connected to the motor controlers and beacuse we use integrated encoders, the RIO must 
publish the encoder data so odometry can be created, to do this, you must publish the data to /ROS/Starboard and /ROS/Port

In Java, the networktable object must be defined somewhere global and staticly assigned (its always the same instance of the object everywhere)
In my example, i defined this data in `RobotMap.java`
```
// NetworkTables
public static NetworkTableInstance networkTableInst; // The instance of networktables (system wide)
public static NetworkTable rosTable; // The table object
public static NetworkTableEntry starboardEncoderEntry; // An entry objecy
public static NetworkTableEntry portEncoderEntry;
public static String rosTablename = "ROS"; // The string name of the table
public static String starboardEncoderName = "Starboard";
public static String portEncoderName = "Port";
```

and initalized everything in `Robot.java`
```
// Setup networkTables
RobotMap.networkTableInst = NetworkTableInstance.getDefault(); // Get the default instance of network tables on the rio
RobotMap.rosTable = RobotMap.networkTableInst.getTable(RobotMap.rosTablename); // Get the table ros
RobotMap.starboardEncoderEntry = RobotMap.rosTable.getEntry(RobotMap.starboardEncoderName); // Get the writable entries
RobotMap.portEncoderEntry = RobotMap.rosTable.getEntry(RobotMap.portEncoderName);
```

Every packet you must update these values with the current values of the encoders (in this case doubles)
```
RobotMap.starboardEncoderEntry.setDouble(Robot.drivetrain.getDriveEncoderStarboard());
RobotMap.portEncoderEntry.setDouble(Robot.drivetrain.getDriveEncoderPort());
```
# Drivetrains
A _drivetrain_ is a group of motors used on a chassis so that the main body of the robot can drive along a surface. Think about the base of a car. You have four wheels connected to axles that spin in order for the car to move. This is what a drivetrain is. There are several different types of drivetrains you can utilize in FTC. FTCLib contains multiple drivebases, or drivetrains, that you can use: differential, h-drive, swerve, and mecanum.

## Differential
A differential drivetrain utilizes the two sides of the drivebase as separate but cohesive entities. The left side moves as one and the right side moves as one. Think about a single motor turns all the wheels in a chain as one unit. This is how a differential drivetrain works, but with multiple motors acting as one.

### Tank Drive
The first type of differential drive method is the tank drive. You have two speeds: the speed of the left side, and the speed of right. Think about controlling the drivetrain with two joysticks: the left joystick controls the speed and direction of the left side, and the right joystick controls the speed and direction of the right side.

### Arcade Drive
An arcade drive uses two vectors to control the direction and speed of the robot: the vertical vector controls the vertical direction and speed of the robot, and the horizontal vector controls the turn speed and direction of the robot. These two vectors combine to give a resultant vector that represents the overall direction of the robot.

## Mecanum
A mecanum drive uses special wheels known as mecanum wheels. These wheels have rollers that apply a slippage force that causes the robot to have 360 degrees of translational movement. The horizontal movement that this drivetrain can perform is known as strafing.

## Swerve
A swerve drive as the same movement abilities as a mecanum drive, but it uses two motors in a geared pattern to spin and rotate the wheels. A swerve drive, unlike mecanum, has traction. However, the swerve modules are expensive and difficult to comprehend.

## H-Drive
H-Drive, or holonomic drive, is a drivetrain that allows one to have 360 degrees of translational movement. In fact, mecanum and swerve drives are types of holonomic drives. However, with the H-Drive classfile, you can use 3 or 4 motors paired with omniwheels to produce this range of motion.

---
Read the classfiles for more information!

---
# Constructing a Drivebase
In your OpMode, you will need to create a drivebase object. Depending on your drivetrain, you will need to create an instance object for it. We can do this simply within our OpMode. If you are using subsystems for command-based, it will be laid out a bit differently, but the ideas will be the same.

## Creating the Object
Let's say we have a mecanum drivetrain. Let's declare our MecanumDrive object.
```java
private MecanumDrive driveTrain;
```
Then, upon initialization, we need to instantiate the object. This will be done in the `init()` method in iterative and in `runOpMode()` but before `waitForStart();`.
```java
driveTrain = new MecanumDrive(frontLeft, frontRight, backLeft, backRight);
```
In this case, our four drive motors are frontLeft, frontRight, backLeft, and backRight.

## Calling the Drive Methods
Read the comments and documentation from the classfile for MecanumDrive to understand how to use the methods. Here is a sample method call for a basic robot-centric:
```java
driveTrain.driveRobotCentric(gamepad1.left_stick_x,
                             gamepad1.left_stick_y,
                             gamepad1.right_stick_x);
```
Put this in your `loop()` method in iterative or within a code loop in linear (e.g. `while(opModeIsActive()) {}`).
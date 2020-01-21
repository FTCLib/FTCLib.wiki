# Custom Motors
A custom motor is contained within a class file that has been written by the user to include custom methods. This page will discuss how these can be made and a few sample methods.

## The Motor Interface
In the _com.arcrobotics.ftclib_ package, there is a folder labeled hardware. Within this is the sub-folder for motors. In this level, you will see the **Motor.java** file. The import for this interface is `import com.arcrobotics.ftclib.hardware.motors.Motor`. In this file are the instructions for how you can create a custom motor. Let's follow these steps.

### Creating a Class that Implements Motor
In the motors package, create a motor object with a descriptive name. For our example, we will use a motor with the class name YellowJacket435, which represents a goBILDA Yellow Jacket 435 rpm motor.
```java
package com.arcrobotics.ftclib.hardware.motors;

public class YellowJacket435 implements Motor {
  
    /**
     * Common interface for setting the speed of a motor. If motor is inverted
     * {@link #getInverted()}, multiply the speed by -1.
     *
     * @param speed The speed to set. Value should be between -1.0 and 1.0.
     */
    void set(double speed) {
    }

    /**
     * Common interface for getting the current set speed of a motor.
     *
     * @return The current set speed. Value is between -1.0 and 1.0.
     */
    double get() {
      return 0;
    }

    /**
     * Common interface for inverting direction of a motor.
     *
     * @param isInverted The state of inversion true is inverted.
     */
    void setInverted(boolean isInverted) {
    }

    /**
     * Common interface for returning if a motor is in the inverted state or not.
     *
     * @return isInverted The state of the inversion true is inverted.
     */
    boolean getInverted() {
      return false;
    }

    /**
     * Disable the motor.
     */
    @Override
    void disable() {
    }

    /**
     * Set power to the given output that has been calculated using pid calculations.
     */
    void pidWrite(double output) {
    }

    /**
     * Stops motor movement. Motor can be moved again by calling set without having to re-enable the
     * motor.
     */
    void stopMotor() {
    }

}
```
First, you must override all of these methods. The way to do this is to include a DcMotor object as an instance variable as the motor you are controlling. Alternatively, you could use some of the motor objects that are provided in FTCLib. We will use DcMotor for this tutorial, though.
***
So, the first thing that must happen is to implement all the methods. Here is an example below:
```java
package com.arcrobotics.ftclib.hardware.motors;

import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.HardwareMap;

public class YellowJacket435 implements Motor {
  
    private DcMotor m_motor;

    public YellowJacket435(HardwareMap hMap, String name) {
      m_motor = hMap.get(DcMotor.class, name);
    }

    /**
     * Common interface for setting the speed of a motor. If motor is inverted
     * {@link #getInverted()}, multiply the speed by -1.
     *
     * @param speed The speed to set. Value should be between -1.0 and 1.0.
     */
    @Override
    void set(double speed) {
      m_motor.setPower(speed);
    }

    /**
     * Common interface for getting the current set speed of a motor.
     *
     * @return The current set speed. Value is between -1.0 and 1.0.
     */
    @Override
    double get() {
      return m_motor.getPower();
    }

    /**
     * Common interface for inverting direction of a motor.
     *
     * @param isInverted The state of inversion true is inverted.
     */
    @Override
    void setInverted(boolean isInverted) {
      m_motor.setDirection(!isInverted ? DcMotor.Direction.FORWARD : DcMotor.Direction.REVERSE);
    }

    /**
     * Common interface for returning if a motor is in the inverted state or not.
     *
     * @return isInverted The state of the inversion true is inverted.
     */
    @Override
    boolean getInverted() {
      return m_motor.getDirection() == DcMotor.Direction.REVERSE;
    }

    /**
     * Disable the motor.
     */
    @Override
    void disable() {
       m_motor.close();
    }

    /**
     * Set power to the given output that has been calculated using pid calculations.
     */
    @Override
    void pidWrite(double output) {
      set(output);
    }

    /**
     * Stops motor movement. Motor can be moved again by calling set without having to re-enable the
     * motor.
     */
    @Override
    void stopMotor() {
      set(0);
    }

}
```
### Creating Your Own Methods
Let's go over how we can create our own custom methods for the motor. You can include calculations, pid control, quick commands, etc. Whatever you want. Here are some example methods you might use if you have an encoder paired to a motor:
```java
private double resetVal;
public static final double TICKS_PER_REV = 383.6;

public double getEncoderCount() {
  return m_motor.getCurrentPosition() - resetVal;
}

public void resetEncoder() {
  resetVal += getEncoderCount();
}

public void getNumRevolutions() {
  return getEncoderCount() / TICKS_PER_REV;
}
```
## The MotorEx Abstract Class
In the _com.arcrobotics.ftclib_ package, there is a folder labeled hardware. Within this is the sub-folder for motors. In this level, you will see the **MotorEx.java** file. The import for this class is `import com.arcrobotics.ftclib.hardware.motors.MotorEx`. In this file are the instructions for how you can create a custom motor with extended features using this classfile.

Let's say you, again, create the code for a Yellow Jacket. If you take a look in the motors package, you will see two classfiles: MotorImpl and MotorImplEx. We will be creating our custom motor with the MotorImpl class and extending it using MotorImplEx.

### MotorImpl
The MotorImpl classfile has a child class CustomMotor. In your opmode, you can pass the hardware map, name of the motor in the configuration, and the counts per revolution of the output shaft (should be specified in the tech specs of the motor). For example, in the opmode you would call:
```java
MotorImpl myMotor = new MotorImpl(hardwareMap, "random_motor", 383.6);
```
This creates a MotorImpl object that references a motor in the configuration with the name "random_motor". Then, you have access to all the methods that MotorImpl offers!

### MotorImplEx
This is an extended MotorImpl object. Take a look at the classfile itself to understand what it does... it's pretty self-intuitive. There are four ways to create a MotorImplEx object through its four constructors. Take a look at what it does and how it works. There's also an example in the TeamCode folder of this project repository.
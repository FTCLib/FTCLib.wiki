# How to Write an OpMode

## Procedure
Right click on the OpModes directory under _org.firstinspires.ftc.teamcode_ in the TeamCode module in Android Studio and select _New > Java Class_. This will create a new Java classfile that is packaged in _org.firstinspires.ftc.teamcode.OpModes_. Name the opmode whatever you prefer, but make sure it is understandable
by anyone who reads your code.

### Iterative
In your new classfile, next to the class header, type `extends OpMode`. This will make your OpMode an iterative
op mode that contains two methods that need to be overridden: `init()` and `loop()`. The initializer method is what is called when you press the _init_ button on the Driver Station. This is where you will instantiate your hardware. The loop method is what is called when you press the _play_ button on the Driver Station. This will cause the code to repeatedly iterate through the written code until the _stop_ button is pressed on the Driver Station.

Create the overridden methods for `init()` and `loop()`. This can be done as follows:
```java
package org.firstinspires.ftc.teamcode.OpModes;

import com.qualcomm.robotcore.eventloop.opmode.OpMode;

public class MyOpMode extends OpMode {
    
    @Override
    public void init() {
    }

    @Override
    public void loop() {
    }
    
}
```
Finally, you must annotate your OpMode as either a TeleOp or Autonomous. You can do this by adding `@TeleOp(name="")` or `@Autonomous(name="")` above the class header. Make sure the name you give is understandable as this is what will appear on the Driver Station.
```java
package org.firstinspires.ftc.teamcode.OpModes;

import com.qualcomm.robotcore.eventloop.opmode.OpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;

@TeleOp(name="My OpMode")
public class MyOpMode extends OpMode {
    
    @Override
    public void init() {
    }

    @Override
    public void loop() {
    }
    
}
```

### Linear
In your new classfile, next to the class header, type `extends LinearOpMode`. This will make your OpMode a linear
op mode that contains one method to be overridden: `runOpMode()`, which should also throw an InterruptedException as such:
```java
package org.firstinspires.ftc.teamcode.OpModes;

import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;

public class MyOpMode extends LienarOpMode {
    
    @Override
    public void runOpMode() throws InterruptedException {
    }
    
}
```
Inside of the `runOpMode()` method will be all calls made. You should include a method call `waitForStart();` which will
wait to run the code that follows that line until the _play_ button has been pressed on the Driver Station. You can also include a `while (opModeIsActive() && !isStopRequested())` loop that will run the code inside until the _stop_ button is pressed. Finally, you must annotate the classfile the same way you annotate an iterative OpMode:
```java
package org.firstinspires.ftc.teamcode.OpModes;

import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;

@TeleOp(name="My OpMode")
public class MyOpMode extends LinearOpMode {
    
    @Override
    public void runOpMode() throws InterruptedException {
        waitForStart();

        while (opModeIsActive() && !isStopRequested()) {
        }
    }
    
}
```
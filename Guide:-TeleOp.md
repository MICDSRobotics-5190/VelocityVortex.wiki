# Making a Driver-Controlled OpMode
**_Important Documentation: `file:///C:/Users/<YOUR_USERNAME>/Documents/GitHub/MicdsRobotics/ftc_app-master/doc/javadoc/index.html`_**

## Import Statements
There are a lot of things you'll probably want to import, but you'll almost always want some of these:

    import com.qualcomm.robotcore.eventloop.opmode.Disabled;  
    import com.qualcomm.robotcore.eventloop.opmode.OpMode;
    import com.qualcomm.robotcore.eventloop.opmode.TeleOp;  
    import com.qualcomm.robotcore.hardware.DcMotor;
    import com.qualcomm.robotcore.hardware.CRServo;
    import com.qualcomm.robotcore.hardware.Servo;
    import com.qualcomm.robotcore.hardware.DcMotorSimple;
    import com.qualcomm.robotcore.hardware.HardwareMap;
    import com.qualcomm.robotcore.util.ElapsedTime;

Android Studio will also usually prompt you if something's not imported.

## Making the Class

For Teleop, you start with this: 

`@TeleOp(name="<What you want it to show as on the app>", group="<The group you want it in (useful for sorting and grouping)>")`  

You can add `@Disabled` if you want it to not show up in the app. Then you start it off with your actual class declaration:

`public class driveTest extends OpMode { ... }`

You could also just copy the one of the template Opmodes from `\ftc_app-master\FtcRobotController\src\main\java\org\firstinspires\ftc\robotcontroller\external\samples` - Look for an iterative OpMode template.

## Declaring Hardware

To use motors, we need to somehow find a way to send voltages to the Core Power Distribution Module... luckily, FIRST's whole app comes with a lot of tools that we just imported to help us do that. All we need to do is declare the objects that we want to use; their objects do a lot of the work behind the scenes.

So to do that, we just declare an object like normal, of whatever we need. Their value should be set to null in the class, because it's better to get the hardware values after initializing so that you can change the configuration file on the fly. It'll look something like this:

    private DcMotor leftMotor = null;
    private DcMotor rightMotor = null;

    private CRServo spinner = null;
    private Servo hitter = null;

Now we can go into the initialization. 

## Initialization

Initialization is the first time we're really going to have to think. Now is the time we're going to link those objects we just created to actual hardware connected to the robot (based on the configuration file). Remember what we put inside the strings, because that's the key to linking this to that configuration file, which we will create at the end.

### Assigning our objects to real objects
To do that, we'll set the objects equal to one of these statements: `hardwareMap.<object type>.get("<name in config>");`, which effectively just sets the object to the actual object in real life that we need it to be. All the motor values and positions and everything matches up with what's happening in real life, so the object in the code basically becomes the object in real life for all of our purposes. Now we can work with those values.

The whole statements should look something like this:

    leftMotor = hardwareMap.dcMotor.get("left motor");
    spinner = hardwareMap.crservo.get("spinner");

### Preparing the motors and servos

Now that they're set up, it's a good idea to prepare them to actually be used. Technically this step isn't required, as there are many other ways to get the motors working properly, but it's a lot easier to reverse directions and set modes here to make the code easier to read and change.

#### Setting Directions

The first big thing is to set the motor directions. They can either be forward or reverse, and it's really difficult to know which one you should use before you test, so I recommend just picking one and seeing if it's correct when you test for the first time. Anyway, to set, you're going to use `setDirection()`, a method in DcMotor. We don't really need to understand how this functions directly (although if you're really interested and have nothing better to do you could probably dig it up somehow), but we do need to understand how to use it.

To use it, you call it on a DcMotor object, with a direction in its parameter. The two directions we have are:

    DcMotor.Direction.REVERSE
    DcMotor.Direction.FORWARD

two constants that correspond to forward and backward. After you're done, the whole statement should look something like this:

    leftMotor.setDirection(DcMotor.Direction.REVERSE);
    spinner.setDirection(Servo.Direction.FORWARD);

#### Setting Modes

The other big thing is to set the all the motors' modes. There are a few big modes for us to keep in mind:

* `DcMotor.RunMode.RUN_WITHOUT_ENCODER` - This is probably the most common mode for using during Tele-op, which is simply running without any extra interference or data from encoders that may or may not be attached to the motors. Using `setPower()` directly translates to the voltage needed for the motors (0 is the min, 1 is the max; negative values move it in reverse)
* `DcMotor.RunMode.RUN_USING_ENCODER` - Probably not too common during TeleOp, but still definitely important to cover. The motors use encoder values and a set max speed to run at specific velocities. This allows for very precise movement, but because TeleOp is controlled by a driver, it's usually easier and more consistent to just ignore them since joysticks can get the same result with or without encoders. Requires an encoder.
* `DcMotor.RunMode.RUN_TO_POSITION` - Very niche uses in TeleOp. This forces the motors to rotate in whatever direction is necessary to get to a certain position. There's usually no need during TeleOp when you can just drive it to whatever position you need, but it's possible that this could be used for other motors separate from the drivetrain. Requires an encoder.
* `DcMotor.RunMode.STOP_AND_RESET_ENCODERS` - This mode isn't really intended for use with motors for extended periods of time. It's just used inside of TeleOp or Autonomous programs to reset the encoder values to 0 (doesn't move the wheels, just sets the current state as the new 0) and stops the motors. You have to set them to something else after if you want to use them. Requires an encoder.

And that's all of them. So, once you pick the one you think would be most suited for the program, we can actually set it. It's going to be very similar to setting the direction, just this time we're using `setMode()`. The end result will be something like this:

    leftMotor.setMode(DcMotor.RunMode.RUN_WITHOUT_ENCODER);
    rightMotor.setMode(DcMotor.RunMode.RUN_TO_POSITION);

You're all set now! Time to get into the fun stuff!

## The Loop

swag yo
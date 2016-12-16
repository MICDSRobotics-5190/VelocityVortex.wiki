# Making a Driver-Controlled OpMode
**_Important Documentation: file:///C:/Users/<YOUR_USERNAME>/Documents/GitHub/MicdsRobotics/ftc_app-master/doc/javadoc/index.html_**

## Import Statements
There are a lot of things you'll probably want to import, but you'll almost always want some of these:

`import com.qualcomm.robotcore.eventloop.opmode.Disabled;`  
`import com.qualcomm.robotcore.eventloop.opmode.OpMode;`  
`import com.qualcomm.robotcore.eventloop.opmode.TeleOp;`  
`import com.qualcomm.robotcore.hardware.DcMotor;`  
`import com.qualcomm.robotcore.hardware.CRServo;`  
`import com.qualcomm.robotcore.hardware.Servo;`  
`import com.qualcomm.robotcore.hardware.DcMotorSimple;`  
`import com.qualcomm.robotcore.hardware.HardwareMap;`  
`import com.qualcomm.robotcore.util.ElapsedTime;`

Android Studio will also usually prompt you if something's not imported.

## Making the Class

For Teleop, you start with this: `@TeleOp(name="<What you want it to show as on the app>", group="<The group you want it in (useful for sorting and grouping)>")`  

You can add `@Disabled` if you want it to not show up in the app. Then you start it off with your actual class declaration:

`public class driveTest extends OpMode { ... }`

You could also just copy the one of the template Opmodes from \ftc_app-master\FtcRobotController\src\main\java\org\firstinspires\ftc\robotcontroller\external\samples


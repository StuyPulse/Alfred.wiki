# Background
Team 694 uses the limelight as a way to assist the driver in getting to their target as fast as possible. In order to do this optimally, certain constants must be tuned. Consequently, in order to understand these constants, we must first understand how the structure of the program works.

**This code uses [Limelight.java](https://github.com/Team694/Alfred/blob/master/src/main/java/frc/util/Limelight.java) to interface with the limelight.**

# Structure of DrivetrainDriveCommand
Here is some simplified code for the drivetrain:

```java
public class DrivetrainDriveCommand extends Command {
    protected double speed = 0;
    protected double turn = 0;
    protected boolean quickTurn = true;

    public DrivetrainDriveCommand() {
        requires(Robot.drivetrain);
    }

    @Override
    protected void execute() {
        setSpeed();
        setTurn();
        setQuickturn();
        updateDrivetrain();
    }

    protected void setSpeed() {
        speed = 0;
        speed += Math.pow(Robot.oi.driverGamepad.getRawRightTriggerAxis(), 2);
        speed -= Math.pow(Robot.oi.driverGamepad.getRawLeftTriggerAxis(), 2);
    }

    protected void setTurn() {
        turn = Robot.oi.driverGamepad.getLeftX();
    }

    protected void setQuickTurn() {
        quickTurn = Math.abs(speed) < RobotMap.QUICKTURN_THRESHOLD;
        
        if (quickTurn) {
            turn /= RobotMap.QUICKTURN_SPEED;
        }
    }

    protected void updateDrivetrain() {
        Robot.drivetrain.curvatureDrive(speed, turn, quickTurn);
    }

    @Override
    protected boolean isFinished() {
        return false;
    }
}
```
_Notice: There is actually more code than this, but that code either plays a role in enabling and disabling the LEDs on the limelight or squaring the inputs of the controller. They were omitted for simplicity._

This code breaks down the drivetrain into its simple parts. The reason for this is so that any part can be overriden when implementing the limelight. Our actual code is [DrivetrainDriveCommand.java](https://github.com/Team694/Alfred/blob/master/src/main/java/frc/robot/commands/DrivetrainDriveCommand.java), which contains some extra unrelated features.

## Current Constants and What They Do:
1. ## QUICKTURN_THRESHOLD
    * This determines the speed at which the drivetrain will switch into quickturn. Curvature drive changes the path of the robot so that it turns similarly to the wheels of a car, which allows for easier driving. The downside to this is that the robot is not able to turn in place, which quickturn remedies. Therefore, if the speed of the robot is below this threshold, the robot will use quick turn. 
    * **Recommended Value:** 0.05 to 0.02

2. ## QUICKTURN_SPEED
    * This determines the speed at which the robot will turn when the robot switches into quickturn. Quickturn is more startling than curvature drive because it can often turn too fast. You may want to slow this down.
    * **Recommended Value:** 0.5 to 0.2

# Implementing AutomaticTurnCommand
No driver is ever perfect, and all will definitely appreciate assistance with aiming the game pieces. With the limelight, this is easy to implement. `Limelight.getTargetXAngle(),` can determine the amount needed to turn for alignment to the target.

Here is the class that would be used to have the robot turn towards the target:
```java
public class AutomaticTurnCommand extends DrivetrainDriveCommand {

    @Override
    protected void initialize() {
        setInterruptible(false);
    }

    @Override
    protected void setTurn() {
        // Get Gamepad Input
        super.setTurn();

        // If Using CV
        if(Limelight.hasValidTarget()) {
            // Get Turn Div from Smart Dash Board
            double turnDiv = SmartDashboard.getNumber("TURN_DIV", RobotMap.CV.TURN_DIV);
            double moveTurnMult = SmartDashboard.getNumber("MOVE_TURN_MUL", RobotMap.CV.MOVE_TURN_MUL);

            // Take The Square Root of the X Angle
            double turnDelta = Limelight.getTargetXAngle();
            turnDelta = Math.signum(turnDelta) * Math.sqrt(Math.abs(turnDelta));

            // Increase Turning if robot is moving faster
            turnDelta *= Math.max(moveTurnMult * speed, 1);

            // Scale the Turn Delta
            turnDelta /= turnDiv;

            // Add Turn Delta to Turn
            turn += turnDelta;
        }
    }
}
```
This extends the DrivetrainDriveCommand class, which allows it to drive the robot by itself. The inclusion of `super.setTurn()` still allows the usage of the controller inputs to add to the limelight's turn value.

`Limelight.hasValidTarget()` determines if there is a target to aim at, or if the limelight is working at all.

First, the constants used for turning the robot must be obtained.
```java
double turnDiv = SmartDashboard.getNumber("TURN_DIV", RobotMap.CV.TURN_DIV);
double moveTurnMult = SmartDashboard.getNumber("MOVE_TURN_MUL", RobotMap.CV.MOVE_TURN_MUL);
```
SmartDashboard can be used to quickly change these values during testing, but it is good practice to update these constants in RobotMap or any similar constants file.

## Current Constants and Their Purposes:
1. ## TURN_DIV
    * When the limelight returns the angle that the target is in its camera, it returns a value from -27 to 27, but when sending turn values to the drive train, you must send a value from -1 to 1. In order to do this, you must divide this number in order to scale it. 

    * **How To Tune:** 
        * If your robot turns to the target to slowly, or does not reach it at all, decrease this value

        * If your robot overshoots or oscillates, increase this value

    * **Recommended Value:** 16 to 24 *(When used **after** MOVE_TURN_MUL and square rooting)*

2. ## MOVE_TURN_MUL
    * This constant is a bit complicated. If the robot is moving faster, turning has less of an effect, meaning that you must increase the amount you are attempting to turn.

    * **How To Tune:**

        * Increase if robot crashes into the side of the target when moving. Decrease if you feel like it, or oscillates

    * **Recommended Value:** 3 to 8, we use 6.3

3. ## Limelight.X_ANGLE_SHIFT
    * In newer versions of our Limelight.java, there is a variable called `Limelight.X_ANGLE_SHIFT` which is used as an offset, make sure you update this before tuning. 

    * **How To Tune:** Drive up to the target using Autodrive, if it turns too far left increase, too far right, decrease

## How Automatic Turn Works
Now that we have these constants, how do we implement them?

Next, lets start the code off by getting the x offset from the limelight:
```java
double turnDelta = Limelight.getTargetXAngle();
turnDelta = Math.signum(turnDelta) * Math.sqrt(Math.abs(turnDelta));
``` 

We store this in turnDelta so that we may modify the AutomaticTurn value, without affecting the entire bots turn value. 

We first get the X Offset, then we take the square root, but because of weird things that SQRT does with negative numbers, we add back the negative values using `Math.signum(turnDelta)`. We found that by taking the square root of the X Offset, the motors would be less likely to stall at small values.

After that, you must then multiply `turnDelta` if the robot is moving too fast. 
```java
turnDelta *= Math.max(moveTurnMult * speed, 1);
```

This takes the speed and multiplies it by MOVE_TURN_MUL. We use Math.max to make sure that if this value ever drops below 1, your robot is still able to turn.

Lastly, you scale the turn delta, and then add it to the drivetrains turn value:
```java
turnDelta /= turnDiv;
turn += turnDelta;
```

# Implementing AutomaticDriveCommand

AutomaticDrive is just driving up to the target and turning at the same time. While this seems more complex than AutomaticTurn, it is very simple:
```java
public class AutomaticDriveCommand extends AutomaticTurnCommand {

    @Override
    protected void setSpeed() {
        super.setSpeed();
        if (Limelight.hasValidTarget()) {
            double targetXValue = Math.abs(Limelight.getTargetXAngle());
            targetXValue /= SmartDashboard.getNumber("SPEED_WHILE_TURNING", RobotMap.SPEED_WHILE_TURNING);

            double accel = Limelight.MAX_X_ANGLE - targetXValue;
            accel /= Limelight.MAX_X_ANGLE;

            accel *= SmartDashboard.getNumber("AUTOMATIC_DRIVE_SPEED", RobotMap.AUTOMATIC_DRIVE_SPEED);

            speed += accel;
        }
    }
}
```

This code only has 2 constants, both of which are extremely simple to understand, unlike AutomaticTurnCommand. By extending off of AutomaticTurnCommand, we only need to change `setSpeed()` in order to drive up to the target. 

The way we do this is by moving at a constant speed `AUTOMATIC_DRIVE_SPEED`, but slowing down if we are at a steep angle from the target.

We slow down the robot at steep angles with:
```java
double targetXValue = Math.abs(Limelight.getTargetXAngle());
targetXValue /= SmartDashboard.getNumber("SPEED_WHILE_TURNING", RobotMap.SPEED_WHILE_TURNING);

double accel = Limelight.MAX_X_ANGLE - targetXValue;
accel /= Limelight.MAX_X_ANGLE;
```

We make a proportion, where the higher the X Offset, the more accel is slowed down. 

We then send these values to the robot with:
```java
accel *= SmartDashboard.getNumber("AUTOMATIC_DRIVE_SPEED", RobotMap.AUTOMATIC_DRIVE_SPEED);
speed += accel;
```

We multiply by AUTOMATIC_DRIVE_SPEED to slow down the driver to whatever is most accurate.

## Current Constants and What They Do:

1. ## SPEED_WHILE_TURNING
    * This value tells the robot how much to slow down when the robot is at a steep angle. Say you are at the steepest angle, if this is 1, the robot will not move. If this is 2, the robot will move at 1/2 speed. If this is 3, it will move at 2/3 speed and so on.
    
    * **How To Tune:** Approach the target at a weird angle. If the robot drives so that the target is out of view, or not turning enough, decrease this, but do not go lower than 1.
    
    * **Recommended Value:** 1 to 3

2. ## AUTOMATIC_DRIVE_SPEED
    * This is the maximum speed at which the robot can move during AutomaticDrive.

    * **How To Tune** Determine if the robot moves too fast or too slow during AutomaticDrive. It may be moving to fast if it can not reach the target.

    * **Recommended Value:** 0.25 to 0.4 (Depends on Drivetrain)
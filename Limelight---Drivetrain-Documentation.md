# Background
Team 694 uses the limelight as a way to assist the driver in getting to their target as fast as possible. In order to do this optimally, we must tune certain constants. To understand these constants, we must first understand how the structure of the program works.

**This code uses [Limelight.java](https://github.com/Team694/Alfred/blob/master/src/main/java/frc/util/Limelight.java) to interface with the limelight.**

# Structure of DrivetrainDriveCommand
Here is some simplified code for the drivetrain:

```java
public class DrivetrainDriveCommand extends Command {
    // Variables to feed to curvature drive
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
        // Reset the speed to prevent this from becoming acceleration
        speed = 0;

        // Set speed to the axes of the triggers
        speed += Math.pow(Robot.oi.driverGamepad.getRawRightTriggerAxis(), 2);
        speed -= Math.pow(Robot.oi.driverGamepad.getRawLeftTriggerAxis(), 2);
    }

    protected void setTurn() {
        turn = Robot.oi.driverGamepad.getLeftX();
    }

    protected void setQuickTurn() {
        // Enable Quick Turn if robot is not moving
        quickTurn = Math.abs(speed) < RobotMap.QUICKTURN_THRESHOLD;
        
        if (quickTurn) {
            // Slow down quick turn as it is only used
            // when the driver is scoring
            turn /= RobotMap.QUICKTURN_SPEED;
        }
    }

    // Sub commands for each curvature drive variable
    protected void updateDrivetrain() {
        Robot.drivetrain.curvatureDrive(speed, turn, quickTurn);
    }

    @Override
    protected boolean isFinished() {
        return false;
    }
}
```

This code breaks down each part of the drive train into its simple parts. The reason that we do this is so that we can override any part that we want when implementing the limelight. Our real code is [DrivetrainDriveCommand.java](https://github.com/Team694/Alfred/blob/master/src/main/java/frc/robot/commands/DrivetrainDriveCommand.java), which contains some extra unrelated features.

## Current Constants, and what they do:
1. ## QUICKTURN_THRESHOLD
    * This determines the speed at which the drivetrain will switch into a quick turn. Curvature drive changes the path of the robot, like turning the wheels of a car, making it easier to drive. The downside to this is that you can not turn in place. Quickturn lets you turn in place. So if the speed of the robot is below this threshold, use quick turn. 
    * **Recommended Value:** 0.05 - 0.02

2. ## QUICKTURN_SPEED
    * This determines the speed at which the robot will turn when the robot switches into quick turn. Quick turn is more startling than curvature drive, and can often turn too fast, so you may want to slow this down.
    * **Recommended Value:** 0.5 - 0.2

# Implementing Automatic Turn
Your driver is not perfect, so you may want to assist him in his aim. With the limelight, this is really easy. Using `Limelight.getTargetXAngle()`, we can determine the amount we need to turn to get to the target.

So here is the class that we would use to have the robot turn towards the target:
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
This extends the DrivetrainDriveCommand class, meaning it can drive the robot by itself. By using `super.setTurn()`, we can still use the controllers inputs add to the limelight's turn value.

We can use `Limelight.hasValidTarget()` to determine if there is a target to aim at, or if the limelight is even working.

First, we must get the constants we will use to turn the robot.
```java
double turnDiv = SmartDashboard.getNumber("TURN_DIV", RobotMap.CV.TURN_DIV);
double moveTurnMult = SmartDashboard.getNumber("MOVE_TURN_MUL", RobotMap.CV.MOVE_TURN_MUL);
```
We use SmartDashboard to quickly change these values during testing, but you must update your constants in RobotMap or any constants file you have.

## Current Constants, and what they do:
1. ## TURN_DIV
    * When the limelight returns the angle that the target is in its camera, it returns a value from -27 to 27, but when sending turn values to the drive train, you must send a value from -1 to 1. In order to do this, you must divide this number in order to scale it. 

    * **How To Tune:** 
        * If your robot turns to the target to slowly, or does not reach it at all, decrease this value

        * If your robot overshoots, or oscillates, increase this value

    * **Recommended Value:** 16-24 *(When used before MOVE_TURN_MUL and square rooting)*

2. ## MOVE_TURN_MUL
    * This constant is a bit complicated. If the robot is moving faster, turning has less of an effect, meaning that you must increase the amount you are attempting to turn.

    * **How To Tune:**

        * I don't remember, Update this part of the wiki.

    * **Recommended Value:** 3-8, we use 5.5

3. ## Limelight.X_ANGLE_SHIFT
    * In newer versions of our Limelight.java, there is a variable called `Limelight.X_ANGLE_SHIFT` which is used as an offset, make sure you update this before tuning. 

    * **How To Tune:** Drive up to the target using Autodrive, if it turns too far left decrease, too far right, increase

## How Automatic Turn Works
Now that we have these constants, how do we implement them?

Next, lets start the code off by getting the x offset from the limelight:
```java
double turnDelta = Limelight.getTargetXAngle();
turnDelta = Math.signum(turnDelta) * Math.sqrt(Math.abs(turnDelta));
``` 

We store this in turnDelta so that we may modify the autoturn turn value, without effecting the entire bots turn value. 

We first get the X Offset, then we take the square root, but because of weird things that SQRT does with negitive numbers, we add back the negitive values using `Math.signum(turnDelta)`. We found that by taking the square root of the X Offset, the motors would be less likely to stall at small values.

After that, you must then multiply `turnDelta` if the robot is moving too fast. 
```java
turnDelta *= Math.max(moveTurnMult * speed, 1);
```

This takes the speed, and multiplies it by MOVE_TURN_MUL. We use Math.max to make sure that if this value ever drops below 1, your robot is still able to turn.

Lastly, you scale the turn delta, and then add it to the drivetrains turn value:
```java
turnDelta /= turnDiv;
turn += turnDelta;
```
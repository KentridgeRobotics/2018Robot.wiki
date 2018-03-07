Autonomous

How we make points
Cross the autonomous line
- Able to see the auto line
- Might not be needed if we can measure exactly how far we go down the field.
- Able to see and avoid other robots
- Handle the case of another robot steering into the path that we want to use
- This can make accounting of position more difficult, so we need to keep track of how far we’ve gone down the field, how far left, how far right, and what direction we’re facing.
- Can be implemented as stop and wait for others.
- Steer to get clear of obstacles and across the line
- Know how far you’ve gone
- Be to know when we cross the line
- Can be something that we know by definition. We don’t need to see the line, just to know how far to go to cross it.
- Be able to stop if we cross the line
- Avoid crossing into the opponent’s territory
- See the tape on the field
- Count the number of different white/black colors of tape to cross, don’t cross too many.
- We will need to have bright underlights so our light sensors can tell if we're over white tape, black tape, blue tape, red tape, or carpet.
- We will need some kind of camera or light sensor.

# Placing cubes – switches: SwitchPlacingCommandGroup
- Need to know which side is ours. This is randomly determined at match start time. We can get this information from the driver station just before entering autonomous mode. http://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/826278-2018-game-data-details (probably in Robot.autonomousInit or Robot.automousPeriodic)
- We start off with zero cubes on the robot (current design)
- Need to navigate to the nearest cube: NavigateToCubeCommand
- Pick up the cube by driving forward with the hugger in intake mode: PickUpCubeCommand
- Go to the correct side of the switch, based on the color assignment for the field and our starting position.
- There are vision targets on either side of the switch. Drive to the target: NavigateToSwitchTargetCommand
- Lift the box high enough to clear the switch fence: 1’ 6 ¾ “ high: LiftCubeCommand
- Push the cube off the robot by running the hugger in push mode: DropOffCubeCommand
- (Optional) Look for another cube and start again! (Back to NavigateToCubeCommand)


Placing cubes – scale
- 4’ for low position
- 5’ for neutral
- 6’ for high position
- Ask driver station which side is ours. This is randomly determined at match start time, and available from the field. http://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/826278-2018-game-data-details 
- Ideally go straight along the side, so we don’t need to cross the field?
- Need to be able to go to the correct switch side from any starting location.

Picking up cubes
- What angle is it to the robot
- Identify a cube to be picked up
- Push a cube into position. Use a claw or arm or something and drive towards the cube until it’s straight to the front of the robot.

Placing cubes – general
- Do we want to throw cubes?
- Placing a cube on the switch is at a lower level than placing it on the scale.
- Need to get out of the way if there’s another robot coming

General autonomous
- Use “disabledInit” to forget all the information about previous run.


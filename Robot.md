
<img src="robot-1.png" alt="robot-1" width=200 align="right" />

Here is an overview of how the robot is represented in the code. The robot class `Robot` is used to interface with the state of the robot and send new controls to the motors. The simulation engine (we use [ODE](https://www.ode.org/)) then takes the current state of the robot, applies the control commands and stores the resulting state in the robot class.

Let's go through the most important components that make up our robot:

## Joints

class: `RBJoint`

Each joint connects a parent and child rigid body. You can access them with the pointers `*parent` and `*child`. The connection points are stored in local coordinates of the corresponding rigid body, `pJpos` for the parent and `cJPos` for the child. If the joint is in revolute mode (the default), it describes a rotation around the `rotationAxis`.  The `defaultJointAngle` stores the angle of the default robot pose (for example standing).

A joint can be in different operating modes: position (the default), velocity and force mode. The variable `desiredControlSignal` then controls the desired value, depending on the operating mode the joint is in. For position mode, it would be the desired angle. This is then enforced by a PD controller using the parameters `motorKp`, `motorKd` and `motorFeedback`. If you like, you can change these values to make the robot's motors stiffer or more compliant.

## Rigid bodies

class: `RobotRB`

The state - position, rotation, velocity and angular velocity - of a rigid body is stored in `RBState state`. Every time the simulation is run, the state gets updated. Properties that don't change during the simulation are stored in `RBProperties rbProbs`, such as mass, moment of inertia or end-effector points. 

The parent joint and all child joints are stored in `pJoint` and `cJoints`.  Note that each rigid body has one parent (`pJoint` is a `RBJoint*`), but can have multiple children (`cJoints` is a `vector<RBJoint*>`), since we do not intend to model kinematic loops such as linkages.

## Robot

class: `Robot`

Now we get to the class that describes the whole robot. The base of the robot - the top-most parent in the kinematic structure of the robot - can be accessed with the pointer `RobotRB* root`. Starting from the `root` rigid body you can traverse the kinematic structure by going through all its children joints (`cJoints`) and then follow the child rigid body (`cJPos`) of each joint, and then do the same for all children rigid bodies. If you don't care about the kinematic hierarchy, you can also access all the joints and rigid bodies via `jointList` and `rbList`.

The `forward` and `right` vectors will let you know which way the robot is directed to. 

## End-effectors

A very important part of a robot is its interface with the environment, called the end-effectors. For a walking robot for example, these are the (point) feet. Each rigid body (`RobotRB`) can have multiple end-effectors. The position of each end-effector is stored in the vector `vector<P3D> endEffectorPoints` which is a member of `RBProperties`. Note that the position stored in `endEffectorPoints` is in local coordinates of the rigid body. In the case of the hexapod there is one end-effector per leg, thus `endEffectorPoints` is of size one for the last rigid body of each leg, and of size 0 for all oher rigid bodies. 
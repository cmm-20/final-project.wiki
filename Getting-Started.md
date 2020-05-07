## Getting started

### Build

As with the assignments, run cmake and use your favorite IDE or text editor to edit and compile the code. If you are in a group, then decide on which repository you want to use and invite your collaborators. You can do this in the Github web interface: Settings - Manage Access.

> The thirdparty libraries used in the starter code are downloaded through cmake's "FetchContent". Depending on the speed of your internet connection, running the cmake command might take longer. To view the progress of the downloads, run cmake with `cmake -DFETCHCONTENT_QUIET=OFF ..`.

### Run the app

Run the application with `./src/app/rbsim_app` and you should see something like this:

![hello-robot](/home/moritz/code/cmm20/final-project.wiki/hello-robot.png)

Toggle the play button (or hit the space bar) and after 2s or so, the hexapod should be standing:

![hello-robot-2](/home/moritz/code/cmm20/final-project.wiki/hello-robot-2.png)

You have successfully run the simulation! 

### UI

Click on "my UI" and you will see some examples on how to use ImGui and display and change variables:

![hello-robot-3](/home/moritz/code/cmm20/final-project.wiki/hello-robot-3.png)

Checkout the code to create this UI at the end of the method `App::drawImGui` (file `src/app/app.h`, search for "my UI"). For example, to create an input field for a double, just use this:

```
InputDouble("my double", &myDouble);
```

This single line will both draw the UI element as well as change the value of the variable `myDouble` if it gets edited in the UI input field. There is example code on how to make checkboxes, input fields, buttons, input fields for vectors, and how to make a plot. 

### Change joint angles

In the class `App` (file `src/app/app.h:134`), the method `process`  is called every frame. When you click the play button, in the method `process` the method `computeAndApplyControlInputs` gets called:

```c++
void computeAndApplyControlInputs(double dt) {
	simTime += dt;

	// let's say we want the robot to go from the zero angle configuration
	// (as it is loaded) to the default pose in 2 seconds:
	double interpVal = simTime / 2.0;
	boundToRange(&interpVal, 0, 1.0);

	for(const auto joint : robot.jointList)
		joint->desiredControlSignal = interpVal * joint->defaultJointAngle;
}
```

This sets the `desiredControlSignal` of all joints to a value between 0 and `defaultJointAngle` interpolated by `simTime / 2.0`. 

After this method returns, we are back in the `process` method. We now perform a step in the rigid body simulation with `odeRbEngine->step(dt);`, line `146`.  This `step` function reads the state of the robot, applies the control signals we just set, advances the simulation by a time-step `dt` and writes the new state back to the `Robot` class.

### Write your first piece of code

Now you know how you can add UI elements and change the value of variables, and you know how joint angles are changed and when they get applied. Try to change a joint angle with a `ImGui::InputDouble` or a  `ImGui::SliderScalar` while running the simulation!

Next, you could read the wiki page about the [[Robot]] class, and you should be ready implement Inverse Kinematics. You can also keep browsing the code. For example, you can try to find out how to traverse the robot's kinematic configuration and compute the end-effector positions as a function of the joint angles. If you want to have a way in the UI to control the position, orientation or scale of an object, checkout how `ImGuizmo` is used in the `App` class.

If you get stuck, post an issue on github or ask in one of the upcoming [Q&A sessions](http://crl.ethz.ch/teaching/computational-motion-20/#qa).
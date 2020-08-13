# Unity integration in xavier

Installing Unity simulation
1. Clone `https://github.com/pwrdc/TransdecEnvironment` and switch to branch `xavier_auv_integration` or a branch that has its changes.
5. Download and run Unity Hub.
5. Click add and navigate to the cloned folder.
6. Double click on the added project
7. Select one of the scenes in `Scenes` folder.

Installing communication layer
1. Run `pip install mlagents==0.7.0`
2. Clone `https://github.com/pwrdc/PyTransdec` and switch to branch `xavier_auv_integration` or a branch that has its changes.
3. Navigate to the cloned folder and type in `pip install -e .`

Running Xavier_AUV tasks in simulation
1. Clone this repository and switch to branch `unity_integration` or a branch that has its changes.
2. Make sure that MAINDEF.MODE is set to `SIMULATION_NO_NN` in `definitions.py`
(after you train all of the needed YOLO models you can switch it to `SIMULATION`)
3. Run `python3 -m main`
4. Click Run in the Unity Editor.

Useful debugging utilities inside of the simulation.

When you have the game view focused you can use debugging shortcuts.
- `V` to toggle debug screen on and off
- `1` to randomize environment parameters (lighting, water etc.)
- `2` to randomize scene

### Notes for tasks developers
The simulation won't progress unless its step function is called. That's why calling `time.sleep` doesn't do anything. Instead use sleep method of environment object provided to tasks through their constructor. It will update the simulation until the specified time passes.

In order to speed up the development I provided a mechanism that allows faking object detection by using in-Unity calculations. It is provided as vision argument in tasks' constructors and has same methods as DarknetClient class. When you call `vision.load_model` the simulation will search for all objects with that name and start sending bounding box of the currently closest one. From your perspective it will look no different than as if you were using proper object detection. You can see the bounding box of the selected target in debug menu of the simulation.

All of the rpi sensors and functionality are reimplemented in simulation in `unity/unity_broker` folder. You don't need to do anything special to use them or environment and vision objects. Just write a task conforming to ITaskExecutor interface and start it in the task scheduler. Main and startup classes take care of choosing correct objects for your running mode.
# Jangara Bliss

I build software that helps machines see, decide and move.

Computer engineering senior at Fort Lewis College, graduating May 2027. I start an MSE in Robotics at Penn in Fall 2027. **Looking for a Summer 2027 internship in robotics software, perception or machine learning. Available mid-May to mid-August 2027.** U.S. citizen.

[Website](https://janga786.github.io) · [LinkedIn](https://www.linkedin.com/in/jangarabliss/) · [jangarabliss@gmail.com](mailto:jangarabliss@gmail.com)

<p align="center">
<a href="https://github.com/Janga786/rebot-crack-vision"><img src="images/arm.jpg" width="32%" alt="A robot arm's wrist camera above a gray plate with a crack-shaped groove"></a>
<a href="https://github.com/Janga786/k1_checkout_validator"><img src="images/k1.jpg" width="32%" alt="A small humanoid robot facing a volleyball in a hallway"></a>
<a href="https://github.com/Janga786/hexapod-cpg"><img src="images/hexapod.jpg" width="32%" alt="A six-legged robot on sand"></a>
</p>

*The arm over its test plate, the Booster K1 humanoid, and our six-legged robot at Great Sand Dunes (photo courtesy of Fort Lewis College).*

## Five projects

**[Robot arm that finds a crack and traces it](https://github.com/Janga786/rebot-crack-vision)**<br>
A wrist camera finds a crack-shaped groove in a 3D-printed plate and a real seven-motor arm follows it. 27 of 29 runs in one test session traced their whole planned path; over two earlier days it was 7 of 9.
- **Seeing:** checks that reject printed text, and a score against the plate's CAD file. The crack network is a public one, not mine.
- **Moving:** a 200 Hz control loop in Python over CAN bus, and a safety filter that checks each command my code sends.

**[Testing a pretrained navigation model](https://github.com/Janga786/k1-navila-research)**<br>
The model steers a simulated humanoid from camera pictures and a written instruction. It succeeded in 18.3% of 1,077 episodes. Running the same 300 episodes twice changed 33 results. In eight other episodes the cause points to the simulator's renderer. I trained the walking policy under it, which has only worked in simulation.

**[Walking a humanoid to a cart, in ROS 2](https://github.com/Janga786/k1_checkout_validator)**<br>
ROS 2 nodes that walk a real humanoid to a cart, stop about 1 m away and circle it. It ran in supervised sessions in summer 2026, with no recording in the repo. The cart detector (YOLO-World) and the leg controller (Booster's) are not mine. A dry run needs no robot.

**[Network relay between a robot and a GPU](https://github.com/Janga786/k1-vlm-navigation)**<br>
Sends camera frames from a walking robot to a model on a desktop GPU and brings speed commands back. In May 2026 an early version steered a real humanoid, on its built-in walker, for two short episodes with nobody driving. A script in the repo breaks one part at a time and measures, with a fake robot, how long it is still told to walk.

**[Firmware for a six-legged robot](https://github.com/Janga786/hexapod-cpg)**<br>
One loop on an Arduino Mega drives 18 servos, holds a compass heading, and backs away when a front foot hits something. I led the four-person team that took it to NASA Space Grant's Colorado Robotics Challenge. The firmware extends Mark W's open-source design.

## Experience

- **Senior design, robot arm**, Fort Lewis College, September 2026 to present
- **Research assistant, humanoid robot**, Fort Lewis College, May to August 2026, full-time: the benchmark, the relay and the walk to a cart
- **Team lead, Colorado Robotics Challenge**, October 2025 to April 2026: the six-legged robot
- **Research assistant, computer vision and robotics**, Fort Lewis College, May to August 2025: got two Rethink robot arms running again; a solar-panel hotspot detector I trained on synthetic images took 2nd place at the college's Physics & Engineering Symposium
- **Research assistant, AI and data**, Fort Lewis College, August 2024 to October 2025, part-time: a music-library database for the college radio station

**Languages and tools:** Python (NumPy, PyTorch, OpenCV), C++, C, Verilog, Linux, Git, Docker, ROS 2, CAN bus

**Robot learning:** [behavior cloning and PPO in simulation](https://github.com/Janga786/xembench), most tasks not solved yet

**Coursework:** [robot arm kinematics](https://github.com/Janga786/kuka-kr6-kinematics) · [lidar point clouds](https://github.com/Janga786/lidar-pointcloud-motion-pipeline) · [algorithms in C++](https://github.com/Janga786/cpp-algorithms-portfolio) · [Verilog on an FPGA](https://github.com/Janga786/basys3-fpga-portfolio) · [microcontroller board and sketches](https://github.com/Janga786/arduino-mega-microcontrollers)

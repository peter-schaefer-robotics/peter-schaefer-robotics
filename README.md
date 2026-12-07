## Hi, I'm Peter

Robotics and AI engineer in Munich (M.Sc. Mechatronics and Robotics, TUM). Co-founder and former CTO of EASE, a startup for upper-body exoskeletons in logistics and production. I am interested in tactile sensing, active perception, and learning-based robot control in uncertain, contact-rich, and dynamic robotic scenarios. Previously I also worked on deep-learning-based intention recognition, wearable sensing platforms, robotic actuation, and dexterous robotic hands. More on [LinkedIn](https://www.linkedin.com/in/peter-schaefer-robotics).

### Projects

**[Team brickd](https://github.com/peter-schaefer-robotics/brickd)** 🏆 *Winner of the Intel Physical AI Challenge 2026 in Zurich*: a robot cell that inspects every part before it places it. An SO-101 arm takes spoken orders, grasps Duplo bricks with a vision-language-action model trained in simulation only, checks each brick from up to 18 angles for defects and sorts it by the verdict. Every model runs locally on one Intel Core Ultra laptop, each on the chip that suits it (CPU, Arc iGPU, NPU). [Pitch deck](https://peter-schaefer-robotics.github.io/brickd/) · [Models on Hugging Face](https://huggingface.co/collections/peter-schaefer-robotics/team-brickd-intel-physical-ai-challenge-2026-6b1732a8521c428e95dc4e65)

<a href="https://github.com/peter-schaefer-robotics/brickd"><img src="https://raw.githubusercontent.com/peter-schaefer-robotics/brickd/main/assets/demo.gif" width="480" alt="The SO-101 arm grasps a Duplo brick and turns it in front of the inspection camera"></a>

**[TouchRL](https://github.com/peter-schaefer-robotics/TouchRL)**: a minimal testbed for active tactile perception. A fingertip learns where to touch by reinforcement learning and which shape it feels by supervised learning.

<a href="https://github.com/peter-schaefer-robotics/TouchRL"><img src="https://raw.githubusercontent.com/peter-schaefer-robotics/TouchRL/main/docs/figures/best_game.gif" width="480" alt="A trained agent searches the board and names the hidden shape"></a>

- **[Team cAIble](https://github.com/peter-schaefer-robotics/aic-cAIble-peter)**: our team's entry to Intrinsic's AI for Industry Challenge. A robot arm finds the right port and plugs in a cable in a ROS 2 and Gazebo simulation, with YOLO port detection and compliant insertion guided by the wrist force sensor.
- **[Perceptron to World Models](https://github.com/peter-schaefer-robotics/ai-archs-overview)**: 69 AI model architectures in the order they arrived, from the 1943 McCulloch-Pitts neuron to 2026. [Live page](https://peter-schaefer-robotics.github.io/ai-archs-overview/)

#### Playgrounds

*Small browser sketches I built for fun and as material for educational content. If you are learning one of these ideas, click around and watch it move. They are simplified on purpose: toys for intuition, not reference implementations.*

- **[Careful Bot](https://github.com/peter-schaefer-robotics/careful-bot-finds-target)**: control barrier functions on a robot arm. Draw regions the arm must avoid and watch a safety filter keep it out while it reaches for a target. [Try it](https://peter-schaefer-robotics.github.io/careful-bot-finds-target/)
- **[Robot on a stick](https://github.com/peter-schaefer-robotics/robot_on_a_stick)**: an inverted pendulum on a cart, balanced with model predictive control (MPC). Change the Q and R weights and see how the controller reacts. [Try it](https://peter-schaefer-robotics.github.io/robot_on_a_stick/)
- **[Fitting SAM in a box](https://github.com/peter-schaefer-robotics/fit-sam-in-box)**: click an object in a photo. SAM cuts it out, CLIP names it, and a superquadric is fitted to its 3D shape, all in the browser. [Try it](https://peter-schaefer-robotics.github.io/fit-sam-in-box/)

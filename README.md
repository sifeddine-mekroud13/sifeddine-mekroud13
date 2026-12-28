<img src="images/banner.svg" alt="Sifeddine Mekroud, control and robotics engineer" width="100%">

<p align="center">
<a href="https://www.linkedin.com/in/sifeddine-mekroud-67b4aa23a"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square" alt="LinkedIn"></a>
<a href="mailto:sifeddinemekroud13@gmail.com"><img src="https://img.shields.io/badge/Email-12304a?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://doi.org/10.1007/978-3-031-80301-7_37"><img src="https://img.shields.io/badge/Springer_paper-12304a?style=flat-square" alt="Springer paper"></a>
</p>

Control and robotics engineer. M2 MMVAI (Mechatronics, Machine Vision and AI) at Université Paris-Saclay, after a Master's in Control Engineering.
I design controllers, validate them in simulation, then take them to real hardware: drones, legged robots, industrial arms.

**Looking for a 6-month end-of-studies internship from February 2027** (control, robotics, drones, robot learning).

## Selected projects

<table>
<tr>
<td width="33%" valign="top"><a href="https://github.com/sifeddine-mekroud13/rail-inspection-robot"><img src="images/rail.gif" alt="Rail inspection robot" width="100%"></a><br><b><a href="https://github.com/sifeddine-mekroud13/rail-inspection-robot">Rail inspection robot</a></b><br>ROS 2, Gazebo, MoveIt Servo, Kalman tracking</td>
<td width="33%" valign="top"><a href="https://github.com/sifeddine-mekroud13/Quadrotor-STM32-Flight-Control"><img src="images/quad.jpg" alt="Quadrotor flight controller" width="100%"></a><br><b><a href="https://github.com/sifeddine-mekroud13/Quadrotor-STM32-Flight-Control">Quadrotor flight controller</a></b><br>Bare-metal STM32F411, IMU fusion, attitude control</td>
<td width="33%" valign="top"><a href="https://github.com/sifeddine-mekroud13/deltarobot"><img src="images/delta.gif" alt="Delta robot with vision sorting" width="100%"></a><br><b><a href="https://github.com/sifeddine-mekroud13/deltarobot">Delta robot with vision sorting</a></b><br>Team project, modelling and software lead: MuJoCo, ROS 2, CAD, wiring</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/sifeddine-mekroud13/forklift-precision-docking-rl"><img src="images/forklift.gif" alt="Forklift docking with deep RL" width="100%"></a><br><b><a href="https://github.com/sifeddine-mekroud13/forklift-precision-docking-rl">Forklift docking with deep RL</a></b><br>Master's thesis: SAC, TD3, PPO, DDPG vs PD, PID, MPC; MuJoCo to Gazebo</td>
<td width="33%" valign="top"><a href="https://github.com/sifeddine-mekroud13/g1-punch-slip"><img src="images/g1.gif" alt="Humanoid punch slipping" width="100%"></a><br><b><a href="https://github.com/sifeddine-mekroud13/g1-punch-slip">Humanoid punch slipping</a></b><br>Unitree G1 reacting to webcam punches and voice, real time on a CPU</td>
<td width="33%" valign="top"><a href="https://github.com/sifeddine-mekroud13/reference-gas-compression-twin"><img src="images/twin.png" alt="Gas compressor digital twin" width="100%"></a><br><b><a href="https://github.com/sifeddine-mekroud13/reference-gas-compression-twin">Gas compressor digital twin</a></b><br>Simulated plant, control, OPC UA, health tracking</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/sifeddine-mekroud13/cifar100-pruning-distillation"><img src="images/prune.png" alt="Network pruning and distillation" width="100%"></a><br><b><a href="https://github.com/sifeddine-mekroud13/cifar100-pruning-distillation">Network pruning and distillation</a></b><br>ResNet-34 at half the MACs, same CIFAR-100 accuracy</td>
<td width="33%" valign="top"><a href="https://github.com/sifeddine-mekroud13/voice-controlled-robot"><img src="images/voice.gif" alt="Voice-controlled robot" width="100%"></a><br><b><a href="https://github.com/sifeddine-mekroud13/voice-controlled-robot">Voice-controlled robot</a></b><br>Local Whisper and LLM, validator before any motion</td>
<td width="33%" valign="top"><a href="https://github.com/sifeddine-mekroud13/wrapped-pallet-open-vocab-test"><img src="images/pallet.jpg" alt="Wrapped pallet detection" width="100%"></a><br><b><a href="https://github.com/sifeddine-mekroud13/wrapped-pallet-open-vocab-test">Wrapped pallet detection</a></b><br>Zero-shot detection with Grounding DINO</td>
</tr>
</table>

Also: RL locomotion for a Unitree Go1 at the IBISC lab, deployed on the real robot ([video](https://drive.google.com/drive/folders/1KnbtlJ9zQqbEdtKtn24zX3GuOyihPNEv?usp=drive_link)), and a [Springer paper](https://doi.org/10.1007/978-3-031-80301-7_37) on drone-based pipeline leak detection.

### Stallion VTOL drone

Onboard electronics of **Stallion**, a 3D-printed tilt-rotor VTOL fixed-wing UAV running ArduPilot (QuadPlane), built for vision-based precision landing: two tilting front motors and a tail motor for vertical take-off and landing, then fixed-wing cruise. I integrated and wired the flight controller, GNSS and compass, propulsion, tilt servos, radio link and Raspberry Pi companion computer.

<p>
  <img src="images/stallion_top.jpg" alt="Stallion VTOL, top view" width="62%">
  <img src="images/stallion_build.jpg" alt="Stallion fuselage during assembly" width="36%">
</p>

**[Project repo: hardware, wiring and integration notes](https://github.com/sifeddine-mekroud13/stallion-vtol)**

## Skills

<table>
<tr><td><b>Control</b></td><td><img src="https://img.shields.io/badge/PID-12304a?style=flat-square" alt="PID"> <img src="https://img.shields.io/badge/MPC-12304a?style=flat-square" alt="MPC"> <img src="https://img.shields.io/badge/LQR-12304a?style=flat-square" alt="LQR"> <img src="https://img.shields.io/badge/MPPI-12304a?style=flat-square" alt="MPPI"> <img src="https://img.shields.io/badge/System_identification-12304a?style=flat-square" alt="System identification"> <img src="https://img.shields.io/badge/EKF-12304a?style=flat-square" alt="EKF"> <img src="https://img.shields.io/badge/UKF-12304a?style=flat-square" alt="UKF"></td></tr>
<tr><td><b>Robotics</b></td><td><img src="https://img.shields.io/badge/ROS_2-12304a?style=flat-square&logo=ros&logoColor=white" alt="ROS 2"> <img src="https://img.shields.io/badge/MoveIt_2-12304a?style=flat-square" alt="MoveIt 2"> <img src="https://img.shields.io/badge/PX4-12304a?style=flat-square" alt="PX4"> <img src="https://img.shields.io/badge/ArduPilot-12304a?style=flat-square" alt="ArduPilot"> <img src="https://img.shields.io/badge/MuJoCo-12304a?style=flat-square" alt="MuJoCo"> <img src="https://img.shields.io/badge/Isaac_Lab-12304a?style=flat-square&logo=nvidia&logoColor=white" alt="Isaac Lab"> <img src="https://img.shields.io/badge/Gazebo-12304a?style=flat-square" alt="Gazebo"></td></tr>
<tr><td><b>Learning</b></td><td><img src="https://img.shields.io/badge/PPO-12304a?style=flat-square" alt="PPO"> <img src="https://img.shields.io/badge/SAC-12304a?style=flat-square" alt="SAC"> <img src="https://img.shields.io/badge/TD3-12304a?style=flat-square" alt="TD3"> <img src="https://img.shields.io/badge/Imitation_learning-12304a?style=flat-square" alt="Imitation learning"> <img src="https://img.shields.io/badge/PyTorch-12304a?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"> <img src="https://img.shields.io/badge/JAX-12304a?style=flat-square" alt="JAX"></td></tr>
<tr><td><b>Embedded</b></td><td><img src="https://img.shields.io/badge/STM32-12304a?style=flat-square&logo=stmicroelectronics&logoColor=white" alt="STM32"> <img src="https://img.shields.io/badge/C%2B%2B-12304a?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"> <img src="https://img.shields.io/badge/Jetson-12304a?style=flat-square&logo=nvidia&logoColor=white" alt="Jetson"> <img src="https://img.shields.io/badge/Raspberry_Pi-12304a?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi"></td></tr>
<tr><td><b>Languages</b></td><td>English (C1), French, Arabic</td></tr>
</table>

## Contact

[LinkedIn](https://www.linkedin.com/in/sifeddine-mekroud-67b4aa23a) · sifeddinemekroud13@gmail.com

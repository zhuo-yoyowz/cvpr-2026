<p align="center">
  <img src="https://github.com/zhuo-yoyowz/cvpr-2026/blob/main/cvpr_2026_logo_screenshot.jpg" width=200/>
  <img src="https://user-images.githubusercontent.com/10940214/165389618-63e6b369-76cd-4880-9582-360c58c8675d.png" width=200/>
</p>

# From Perception to Action: Building Efficient and Deployable Robot Intelligence Pipelines with Open-Source Edge AI Toolkits

## Organizers:

[Samet Akcay](https://www.linkedin.com/in/sametakcay/), [Zhuo Wu](https://www.linkedin.com/in/wuzhuo/), [Guy Tamir](https://www.linkedin.com/in/guy-tamir-87098528/), [Michael Paulitsch](https://www.linkedin.com/in/michael-paulitsch/), [Ashutosh Kumar](https://www.linkedin.com/in/ashutoshkumar001/), Tao Xiong, [Adrian Boguszewski](https://www.linkedin.com/in/adrianboguszewski/),  [Sameer 
Sheorey](https://www.linkedin.com/in/sameer-sheorey-a062349/) & [Benjamin Ummenhofer](https://www.linkedin.com/in/benjamin-ummenhofer-07a966293/)


## Overview:

Robotic manipulation has become a flagship application for embodied AI—bringing together 3D vision, 
representation learning, and policy learning—but most pipelines shown in papers still do not translate into a 
reproducible, real-time system that others can run on accessible hardware [1–4]. This tutorial is designed to close that 
“paper-to-robot” gap by teaching an end-to-end, fully open-source workflow for tabletop manipulation on a low-cost 
arm: teleoperated data collection in a standardized dataset format, training and comparing modern visuomotor policies 
(transformer- and diffusion-based controllers, with pointers to emerging foundation policies), simulation scaling via 
fast 3D object digitalization (“neural object cloning”) with physically based rendering assets, and finally model 
conversion and deployment with low-latency optimization to meet control-loop constraints on edge compute. The 
tutorial culminates in a live demo on an affordable LeRobot-style arm, providing attendees with a concrete blueprint 
they can reproduce, benchmark, and extend for their own embodied AI research.


## Outline:

1.	Introduction: Embodied robotic manipulation and tabletop tasks
2.	Module 1: Teleoperation data collection and visuomotor policy training with open-source tools 
3.	Module 2: 3D reconstruction and neural object cloning for simulation-ready assets
4.	Module 3: Model conversion, optimization, and real-time deployment on edge hardware
5.	Module 4: End-to-end perception-to-action pipeline on an affordable robotic arm (live demo) 

All Modules will be evaluated and deployed in an AI PC or edge system. Multiple Computer Vision tasks and Gen AI pipelines on a wide range of HW.

## Tutorial Videos:

These two short videos introduce the Intel Physical AI vision behind this tutorial and show how Physical AI Studio helps developers move from simulation and robot-learning workflows toward deployable edge AI systems. They provide additional context for the hands-on modules, especially the path from perception, policy learning, and simulation to optimized deployment with OpenVINO on AI PCs and edge devices.

- [OpenVINO Physical AI | Intel Software](https://youtu.be/kZV8oqqXM7w)
- [Why do I love the Intel Physical AI Studio | Intel Software](https://youtu.be/f3jT6JX5gbA)


## References: 
[1] M. Oquab et al., “DINOv2: Learning Robust Visual Features without Supervision,” arXiv preprint arXiv:2304.07193, 2023. https://arxiv.org/pdf/2304.07193.

[2] C. Chi et al., “Diffusion Policy: Visuomotor Policy Learning via Action Diffusion,” Robotics: Science and Systems (RSS), 2023. https://arxiv.org/abs/2303.0413.

[3] A. Brohan et al., “RT-1: Robotics Transformer for Real-World Control at Scale,” Robotics: Science and Systems (RSS), 2023. https://arxiv.org/abs/2212.06817.

[4] J. Yu, et al., “π0: A Vision-Language-Action Flow Model for Robotic Foundation Policies”, arXiv, 2025.[Accessed 10 December 2025]

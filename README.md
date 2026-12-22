# Awesome Event-Based Vision for Space Situational Awareness

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![Papers 145](https://img.shields.io/badge/Papers-145-007ec6) ![Last search 2026-11-27](https://img.shields.io/badge/Last%20search-2026--11--27-16845b)

[English](README.md) | [简体中文](README.zh-CN.md)

A curated list of research papers on event-based vision for space situational awareness (SSA).

## Contents

- [Surveys](#reviews) (1)
- [Event-Based Payloads for Space Observation](#payloads) (46)
  - [Detection Performance Modeling and Parameter Optimization for Event-Based Payloads](#sensor-performance) (13)
  - [Ground-Based Observations and Ground Testing](#ground-validation) (18)
  - [In-Orbit Validation and Payload Development](#orbit-payloads) (15)
- [Space Object Perception and State Estimation Using Event-Based Vision](#methods) (89)
  - [Space Object Detection and Tracking](#detection) (36)
  - [Astrometry and Orbit Determination](#orbit-determination) (7)
  - [Light Curve Analysis and Physical Characterization of Space Objects](#photometry) (10)
  - [Spacecraft Relative State Estimation](#relative) (16)
  - [Joint Estimation of 3D Object Structure and Motion](#structure-motion) (5)
  - [Observing-Platform Attitude and Angular Rate Estimation](#attitude) (15)
- [Data and Benchmarks](#datasets) (9)
- [Contributing](#contributing)

<a id="reviews"></a>

<a id="requirements"></a>

## Surveys

> Reviews of research progress, key technologies and emerging directions in event-based vision for space situational awareness.

<a id="surveys"></a>

- **2024** · [事件相机在空间交通管理领域的应用](https://doi.org/10.3969/j.issn.1009-086x.2024.05.011) — *Modern Defense Technology*

<a id="payloads"></a>

<a id="sensors"></a>

## Event-Based Payloads for Space Observation

> Research on detection performance, ground testing, development and in-orbit validation of event-based payloads for space observation.

<a id="sensor-performance"></a>

### Detection Performance Modeling and Parameter Optimization for Event-Based Payloads

> Models of event generation and detection performance, limiting magnitude, noise characteristics and optimization of optical and sensor parameters.

- **2026** · [Advanced EVS Pixel Modeling to Improve Dim RSO Detection up to 2.9× and Enable Accurate Photometric Reconstruction for SDA](https://doi.org/10.1007/s40295-026-00610-1) — *The Journal of the Astronautical Sciences*
- **2026** · [Analysis of Space Target Detection Capability Based on Event Camera](https://doi.org/10.1007/978-981-95-3037-3_7) — *2nd Aerospace Frontiers Conference (AFC)*
- **2026** · [Characterizing, Modeling, and Mitigating Radiation-Induced Noise on Event-Based Vision Sensors for Space Applications](https://doi.org/10.1109/jsen.2026.3734852) — *IEEE Sensors Journal*
- **2025** · [Bias and Denoising Techniques to Improve Dim RSO Detection by up to 2.9x with an Event-based Vision Sensor](https://doi.org/10.64861/NKAH3987) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2025** · [Event-Based Sensor Noise Modeling for Space-Based Space Domain Awareness](https://doi.org/10.1007/s40295-025-00523-5) — *The Journal of the Astronautical Sciences*
- **2025** · [Occultation Observations with Event-Based Vision Sensors](https://doi.org/10.64861/mrcu2949) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2025** · [Theoretical and Empirical Models for Predicting Radiometric Performance of Event Cameras](https://doi.org/10.64861/ylcc6142) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2024** · [Event-Based Sensor Noise Modeling for Space Domain Awareness](https://doi.org/10.64861/DMRL7525) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2024** · [Event-based Vision Sensor Physics-Based Digital Twin for Tuning SSA Use](https://doi.org/10.64861/qbkn9164) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2023** · [Analysis of detection limits in Event-Based Cameras for Space Situational Awareness](https://doi.org/10.64861/irsh2778) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2023** · [Demystifying Event-based Sensor Biasing to Optimize Signal to Noise for Space Domain Awareness](https://doi.org/10.64861/WSIA2186) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2023** · [空间目标事件相机探测能力分析](https://doi.org/10.3788/gzxb20235202.0211001) — *Acta Photonica Sinica*
- **2021** · [Event-based Sensor Model for Space Domain Awareness](https://doi.org/10.64861/miur8663) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*

<a id="ground-validation"></a>

### Ground-Based Observations and Ground Testing

> Space object observations with ground-based telescopes and tests of payload performance and observing capabilities on the ground.

- **2026** · [ARACHNID: A Neuromorphic Camera Array System for Space Situational Awareness](https://doi.org/10.1109/taes.2026.3669869) — *IEEE Transactions on Aerospace and Electronic Systems (TAES)*
- **2025** · [A high-precision calibration method for event cameras towards space situational awareness](https://doi.org/10.1016/j.measurement.2025.117854) — *Measurement*
- **2025** · [Exploring Scale Model On-Orbit Space Situational Awareness with Event Based Sensors](https://doi.org/10.52202/083086-0014) — *IAF Space Operations Symposium*
- **2025** · [Measurement Techniques for Highly Dynamic and Weak Space Targets Using Event Cameras](https://doi.org/10.3390/s25144366) — *Sensors*
- **2025** · [Neuromorphic Cameras in Astronomy: Unveiling the Future of Celestial Imaging Beyond Conventional Limits](https://arxiv.org/abs/2503.15883) — *arXiv*
- **2025** · [Neuromorphic Vision Sensor Noise Characterization and Detection for CubeSat Technology Demonstration Mission](https://doi.org/10.52202/083084-0012) — *International Astronautical Congress (IAC) — 32nd IAA Symposium on Small Satellite Missions*
- **2025** · [Performance Evaluation of CMOS and Neuromorphic-Based Sensors for Ground-Based Space Situational Awareness](https://doi.org/10.52202/083079-0081) — *International Astronautical Congress (IAC) — 23rd IAA Symposium on Space Debris*
- **2025** · [面向航天器直线特征的事件相机在轨标定方法](https://doi.org/10.6052/0459-1879-25-330) — *Chinese Journal of Theoretical and Applied Mechanics*
- **2024** · [Active Neuromorphic Space Imaging and Focusing using Liquid Lenses](https://doi.org/10.36227/techrxiv.173152542.28624013/v1) — *TechRxiv*
- **2024** · [Progress on event-based camera characterization techniques including pre-launch measurements of the Falcon ODIN Space Experiment](https://doi.org/10.1117/12.3026253) — *Unconventional Imaging, Sensing, and Adaptive Optics*
- **2024** · [Radiation-Induced Noise Resilience of Neuromorphic Architectures](https://doi.org/10.2514/1.i011192) — *Journal of Aerospace Information Systems (JAIS)*
- **2023** · [Binocular Telescope for Neuromorphic Space Situational Awareness](https://doi.org/10.64861/byjx7920) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2022** · [A Preliminary Research on Space Situational Awareness Based on Event Cameras](https://arxiv.org/abs/2203.13093) — *arXiv*
- **2021** · [Commercial-off-the-shelf event-based cameras for space surveillance applications](https://doi.org/10.1364/ao.425623) — *Applied Optics*
- **2021** · [Neutron-Induced, Single-Event Effects on Neuromorphic Event-Based Vision Sensor: A First Step and Tools to Space Applications](https://doi.org/10.1109/access.2021.3085136) — *IEEE Access*
- **2019** · [Event-based Sensing for Space Situational Awareness](https://doi.org/10.1007/s40295-018-00140-5) — *The Journal of the Astronautical Sciences*
- **2019** · [Observational evaluation of event cameras performance in optical space surveillance](https://conference.sdo.esoc.esa.int/proceedings/neosst1/paper/475/NEOSST1-paper475.pdf) — *1st ESA NEO and Debris Detection Conference*
- **2019** · [Observations and Design of a new Neuromorphic Event-based All-Sky and Fixed Region Imaging System](https://doi.org/10.64861/kjra7319) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*

<a id="orbit-payloads"></a>

### In-Orbit Validation and Payload Development

> In-orbit operation, environmental qualification, space object observations from orbit and the design and development of event-based payloads.

- **2027** · [Lightsheet anomaly resolution and debris observation (LARADO) test results and pre-launch update](https://doi.org/10.1016/j.actaastro.2026.09.028) — *Acta Astronautica*
- **2026** · [E-STAR: Design and Stratospheric Demonstration of an Event-Based Star-Field and Resident Space Object Imaging Payload](https://doi.org/10.64861/SIZJ7465) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2026** · [EventSat: A CubeSat Mission for Neuromorphic Vision-Based Space Object Detection](https://doi.org/10.14459/2026md1857638) — *5th Symposium on Space Educational Activities (SSEA)*
- **2026** · [Observations of Satellites from an Event-Based Sensor on the International Space Station](https://doi.org/10.64861/QPJC2812) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2025** · [Design and analysis of an event camera payload for space-based object detection on the EventSat 6U CubeSat mission](https://mediatum.ub.tum.de/1833764) — *15th IAA Symposium on Small Satellites for Earth System Observation*
- **2025** · [Event-Based Vision Sensor Lifetime Degradation in Low Earth Orbit](https://doi.org/10.3390/s25216599) — *Sensors*
- **2025** · [Lightsheet Anomaly Resolution and Debris Observation (LARADO)](https://doi.org/10.26077/084b-444f) — *Small Satellite Conference (SmallSat)*
- **2025** · [Lightsheet Anomaly Resolution and Debris Observation (LARADO): Test Results and Pre-Launch Update](https://doi.org/10.52202/083079-0007) — *International Astronautical Congress (IAC) — 23rd IAA Symposium on Space Debris*
- **2025** · [STP-H12-VANTAGE: combining visual and event-based sensing for Earth observation](https://doi.org/10.26077/9623-f434) — *Small Satellite Conference (SmallSat)*
- **2024** · [Falcon ODIN: an event-based camera payload](https://doi.org/10.1117/12.3027694) — *Unconventional Imaging, Sensing, and Adaptive Optics*
- **2024** · [Leveraging Event-Based Cameras for Enhanced Space Situational Awareness: A Nanosatellite Mission Architecture Study](https://doi.org/10.52202/078360-0131) — *International Astronautical Congress (IAC) — 22nd IAA Symposium on Space Debris*
- **2023** · [LARADO On-orbit Optical Detection of Lethal Non-Trackable Debris Progress Update](https://www.hou.usra.edu/meetings/orbitaldebris2023/pdf/6083.pdf) — *2nd International Orbital Debris Conference (IOC)*
- **2023** · [On-orbit optical detection of lethal non-trackable debris](https://doi.org/10.1016/j.actaastro.2023.08.002) — *Acta Astronautica*
- **2022** · [Falcon Neuro: an event-based sensor on the International Space Station](https://doi.org/10.1117/1.oe.61.8.085105) — *Optical Engineering*
- **2022** · [LARADO: A Sensor for On-orbit Detection of Lethal Non-Trackable Debris](https://amostech.com/TechnicalPapers/2022/Optical-Systems_Instrumentation/Nicholas.pdf) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*

<a id="methods"></a>

## Space Object Perception and State Estimation Using Event-Based Vision

> Methods for detecting and tracking space objects, estimating their states, analyzing their physical properties and estimating the state of the observing platform.

<a id="detection"></a>

### Space Object Detection and Tracking

> Detection and image-plane localization of space objects and their components, event stream denoising, data association, tracklet extraction and continuous tracking.

- **2026** · [Asynchronous High-Speed Tracking of Astronomical Objects Using Neuromorphic Camera for Edge Computing](https://doi.org/10.1109/icassp55912.2026.11460932) — *IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)*
- **2026** · [Event-Based Space Target Detection Using Recursive Bayesian Inference](https://doi.org/10.1109/TIM.2026.3742090) — *IEEE Transactions on Instrumentation and Measurement (TIM)*
- **2026** · [Event-Based Warning of Impending Satellite Streak Contamination](https://doi.org/10.64861/UQGR4099) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2026** · [Event-Structured Modeling and Detection of Faint Space Objects with Dynamic Vision Sensor](https://doi.org/10.3788/AOS251200) — *Acta Optica Sinica*
- **2026** · [FPGA-Accelerated Neuromorphic Vision System for Real-Time Orbital Object Detection](https://arxiv.org/abs/2606.20727) — *arXiv*
- **2026** · [Neuromorphic Small-Object Detection for Low-SWaP Space Domain Awareness Architectures](https://doi.org/10.64861/HDIM5190) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2026** · [面向在轨感知的事件视觉空间目标检测方法](https://doi.org/10.19963/j.cnki.2097-4302.2026.02.011) — *空间科学与试验学报*
- **2025** · [An efficient neuromorphic approach for collision avoidance combining Stack-CNN with event cameras](https://publications.spaceops.org/2025/download.php?doc=112__1d1tm695.pdf) — *International Conference on Space Operations (SpaceOps)*
- **2025** · [Attribute-Weighted Time Surface-Based Denoising Method for Space Object Event Streams](https://doi.org/10.1109/JSEN.2025.3557246) — *IEEE Sensors Journal*
- **2025** · [Dynamic Space Object Detection with Neuromorphic Vision Sensors](https://conference.sdo.esoc.esa.int/proceedings/sdc9/paper/197/SDC9-paper197.pdf) — *9th European Conference on Space Debris*
- **2025** · [EBSTracker: event-based space multi-object tracking with bidirectional self-attention and multi-stage data association](https://doi.org/10.1007/s11760-024-03571-w) — *Signal, Image and Video Processing (SIVP)*
- **2025** · [Event-Based Vision and Factor Graph-Based Approach for Sensor Geolocation from Observations of an Orbiting Satellite](https://doi.org/10.33012/2025.20002) — *International Technical Meeting of the Institute of Navigation (ION ITM)*
- **2025** · [Machine Learning for Event-Based Vision Sensor Space Domain Awareness Object Tracking](https://doi.org/10.64861/itif4565) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2025** · [M²Former: Enhancing Event-Based RT-DETR for Robust and Lightweight Space Object Detection](https://doi.org/10.1109/tgrs.2025.3636122) — *IEEE Transactions on Geoscience and Remote Sensing (TGRS)*
- **2025** · [Utilizing Synthetic Event Camera Data for Component Robust Detection in Spacecraft Rendezvous Scenarios](https://doi.org/10.1016/j.ifacol.2025.11.169) — *IFAC-PapersOnLine*
- **2024** · [Backlight and dim space object detection based on a novel event camera](https://doi.org/10.7717/peerj-cs.2192) — *PeerJ Computer Science*
- **2024** · [E-mamba: Using state-space-models for direct event processing in space situational awareness](https://openresearch.surrey.ac.uk/esploro/outputs/conferenceProceeding/E-mamba-Using-state-space-models-for-direct-event/99919366602346) — *Joint European Space Agency SPAICE Conference / IAA Conference on AI in and for Space (SPAICE)*
- **2024** · [Small space target detection using megapixel resolution CeleX-V camera](https://doi.org/10.1117/1.jei.33.5.053002) — *Journal of Electronic Imaging (JEI)*
- **2024** · [Spatial Non-Cooperative Target Detection and Tracking Based on Neuromorphic Sensors](https://doi.org/10.52202/078360-0129) — *International Astronautical Congress (IAC) — 22nd IAA Symposium on Space Debris*
- **2024** · [基于异步事件流的空间点目标跟踪方法](https://doi.org/10.3969/j.issn.1674-1579.2024.01.006) — *Aerospace Control and Application*
- **2024** · [空间点目标神经形态学探测方法](https://doi.org/10.16708/j.cnki.1000-758X.2024.0043) — *Chinese Space Science and Technology*
- **2023** · [Dynamic Vision-Based Satellite Detection: A Time-Based Encoding Approach with Spiking Neural Networks](https://doi.org/10.1007/978-3-031-44137-0_24) — *International Conference on Computer Vision Systems (ICVS)*
- **2023** · [End-to-end space object detection method based on event camera](https://doi.org/10.1117/12.3011053) — *International Conference on Precision Instruments and Optical Engineering (PIOE)*
- **2023** · [Event-Based Weak Target Detection and Tracking for Space Situational Awareness](https://doi.org/10.1109/cyberc58899.2023.00023) — *International Conference on Cyber-Enabled Distributed Computing and Knowledge Discovery (CyberC)*
- **2023** · [Neuromorphic Sensing and Processing for Space Domain Awareness](https://doi.org/10.1109/igarss52108.2023.10282763) — *IEEE International Geoscience and Remote Sensing Symposium (IGARSS)*
- **2023** · [Shake Before Use: Artificial Contrast Generation for Improved Space Imaging using Neuromorphic Event-Based Vision Sensors](https://doi.org/10.64861/nzvq7646) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2023** · [基于事件相机的空间目标事件流降噪算法](https://doi.org/10.3788/irla20220824) — *Infrared and Laser Engineering*
- **2022** · [Detecting Space Objects in Event Camera Data through 3D Point Cloud Processing](https://doi.org/10.64861/auvs2827) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2022** · [Event-Based Sensor Multiple Hypothesis Tracker For Space Domain Awareness](https://doi.org/10.64861/bnun2078) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2022** · [Learned Event-Based Visual Perception for Improved Space Object Detection](https://openaccess.thecvf.com/content/WACV2022/html/Salvatore_Learned_Event-Based_Visual_Perception_for_Improved_Space_Object_Detection_WACV_2022_paper.html) — *IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)*
- **2022** · [Novel Algorithms for Novel Data: Machine Learning for Neuromorphic Data from the International Space Station](https://doi.org/10.64861/HWJJ9344) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2022** · [Real-Time Event-Based Unsupervised Feature Consolidation and Tracking for Space Situational Awareness](https://doi.org/10.3389/fnins.2022.821157) — *Frontiers in Neuroscience*
- **2022** · [星载触发式瞬态目标智能感知算法](https://doi.org/10.3969/j.issn.1674-1579.2022.03.013) — *Aerospace Control and Application*
- **2020** · [Event-Based Noise Filtration with Point-of-Interest Detection and Tracking for Space Situational Awareness](https://space.pitt.edu/sites/default/files/2024-10/Event-Based-Noise-Filtration-with-Point-of-Interest-Detection-and-Tracking-for-Space-Situational-Awareness.pdf) — *Space Imaging Workshop*
- **2020** · [Event-Based Object Detection and Tracking for Space Situational Awareness](https://doi.org/10.1109/jsen.2020.3009687) — *IEEE Sensors Journal*
- **2018** · [Probabilistic Multi Hypothesis Tracker for an Event Based Sensor](https://doi.org/10.23919/icif.2018.8455718) — *International Conference on Information Fusion (FUSION)*

<a id="orbit-determination"></a>

### Astrometry and Orbit Determination

> Astrometric calibration, angular position measurements, initial orbit determination, orbit refinement and accuracy assessment using event observations.

- **2026** · [Angles-Only Orbit Determination with CMOS and Event-Based Optical Measurements: An Experimental Assessment across Orbital Regimes](https://doi.org/10.64861/XPSM9600) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2026** · [Ground-Based Differential Orbit Determination in the XGEO Regime: A Practical Performance Assessment](https://doi.org/10.64861/TIAI2823) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2025** · [AURORAS: Orbit Determination with Just One Look](https://doi.org/10.64861/CBQC3429) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2025** · [The Importance of Differentiating Between Measurements, Estimates, and Validated Hypotheses Generated from Imagers, Photon Counters, and Event-Based Sensors](https://doi.org/10.64861/KRAQ5680) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2023** · [Astrometric calibration and source characterisation of the latest generation neuromorphic event-based cameras for space imaging](https://doi.org/10.1007/s42064-023-0168-2) — *Astrodynamics*
- **2021** · [Astrometric measurements of satellites with Dynamic Vision Sensor](https://conference.sdo.esoc.esa.int/proceedings/sdc8/paper/243) — *8th European Conference on Space Debris*
- **2018** · [Approaches for Astrometry using Event-Based Sensors](https://doi.org/10.64861/kath8403) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*

<a id="photometry"></a>

### Light Curve Analysis and Physical Characterization of Space Objects

> Light curve reconstruction, periodicity analysis, spin estimation, surface reflectance analysis and material identification from brightness variations in event observations.

- **2026** · [Concurrent Frame-based and Event-based Optics as a Tool for Pattern-of-Life Characterization](https://doi.org/10.64861/MKIW3701) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2026** · [Exploring Neuromorphic Cameras for In-Orbit Space Object Classification: A Feasibility Study](https://doi.org/10.1007/978-3-032-17174-0_38) — *International Conference on Applications in Electronics Pervading Industry, Environment and Society (ApplePies)*
- **2025** · [Event Camera Photometry for Non-Resolved Objects](https://doi.org/10.64861/qomc4654) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2025** · [Unlocking Accurate Photometric Reconstruction of Dim, Unresolved Point Source Objects with an Event-based Vision Sensor](https://doi.org/10.64861/YHWN4801) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2024** · [Recovery of Periodic Signals in Event Camera Data: Theory and Empirical Results](https://doi.org/10.64861/afgm2134) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2023** · [Neuromorphic Sensor Event-Rate Monitoring for Satellite Characterization](https://doi.org/10.2514/1.a35474) — *Journal of Spacecraft and Rockets (JSR)*
- **2022** · [Evaluation of Event-Based Sensors for Satellite Material Characterization](https://doi.org/10.2514/1.a35015) — *Journal of Spacecraft and Rockets (JSR)*
- **2022** · [Lightcurve generation using neuromorphic event-based sensors](https://ccd.aiub.unibe.ch/publist/data/2022/artproc/JR_IAC2022.pdf) — *73rd International Astronautical Congress (IAC)*
- **2022** · [Simulation and Analysis of Event Camera Data for Non-Resolved Objects](https://doi.org/10.64861/bcqo3871) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2018** · [Space Target Motion Salient Classification using Polarimetric Retina Vision Sensing Principles](https://doi.org/10.1109/ist.2018.8577175) — *IEEE International Conference on Imaging Systems and Techniques (IST)*

<a id="relative"></a>

### Spacecraft Relative State Estimation

> Estimation of relative position, velocity, attitude and motion during spacecraft rendezvous and proximity operations using line-of-sight observations or target geometry.

- **2026** · [A Cascaded Architecture for Illumination-Robust 6-DoF Spacecraft Pose Estimation Using Event Cameras](https://openaccess.thecvf.com/content/CVPR2026W/AI4Space/html/Zhang_A_Cascaded_Architecture_for_Illumination-Robust_6-DoF_Spacecraft_Pose_Estimation_Using_CVPRW_2026_paper.html) — *IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) Workshops — AI4Space*
- **2026** · [Direct Regression and Geometric Recovery for Event-based Spacecraft Pose Estimation](https://arxiv.org/abs/2611.09717) — *arXiv*
- **2026** · [Efficient Onboard Spacecraft Pose Estimation with Event Cameras and Neuromorphic Hardware](https://openaccess.thecvf.com/content/CVPR2026W/AI4Space/html/Rathinam_Efficient_Onboard_Spacecraft_Pose_Estimation_with_Event_Cameras_and_Neuromorphic_CVPRW_2026_paper.html) — *IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) Workshops — AI4Space*
- **2026** · [Event-RGB fusion for spacecraft pose estimation under harsh lighting](https://doi.org/10.1016/j.ast.2025.111039) — *Aerospace Science and Technology*
- **2026** · [From Spatiotemporal Decoupling to Kinematic Smoothing: A Robust Pipeline for Event-Based Spacecraft Pose Estimation](https://openaccess.thecvf.com/content/CVPR2026W/AI4Space/html/Zeng_From_Spatiotemporal_Decoupling_to_Kinematic_Smoothing_A_Robust_Pipeline_for_CVPRW_2026_paper.html) — *IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) Workshops — AI4Space*
- **2026** · [Polarity--Time Interaction and Multi-Level Reliability for Event-Based Spacecraft Pose Estimation](https://arxiv.org/abs/2610.36625) — *arXiv*
- **2026** · [Recurrent Vision Transformers for Event-Based Spacecraft Pose Estimation Under Slow Relative Motions](https://arxiv.org/abs/2610.25622) — *arXiv*
- **2026** · [UE-pose: uncertainty-driven cross-modal fusion of event and RGB imagery for spacecraft pose estimation](https://doi.org/10.1016/j.asr.2026.08.069) — *Advances in Space Research (ASR)*
- **2025** · [6-DOF Relative Pose Estimation For Non-cooperative Spacecraft Using Event Streams](https://doi.org/10.13009/EUCASS2025-144) — *11th European Conference for Aeronautics and Space Sciences (EUCASS)*
- **2025** · [Cross-modal fusion of monocular images and neuromorphic streams for 6D pose estimation of non-cooperative targets](https://doi.org/10.1016/j.ast.2025.110338) — *Aerospace Science and Technology*
- **2025** · [Guidance navigation and control for approaching upper-stage rocket body using illumination-robust event camera](https://doi.org/10.1299/mej.24-00447) — *Mechanical Engineering Journal*
- **2025** · [Mixing data-driven and geometric models for satellite docking port state estimation using an RGB or event camera](https://roboticimaging.org/Papers/legentil2025mixing.pdf) — *IEEE International Conference on Robotics and Automation (ICRA)*
- **2024** · [Event data processing and filtering for far-field spacecraft rendezvous](https://s3.amazonaws.com/amz.xcdsystem.com/A464D031-C624-C138-7D0E208E29BC4EDD_abstract_File24217/FinalPaperUpload_197_0930105539.pdf) — *AAS/AIAA Astrodynamics Specialist Conference*
- **2024** · [Spiking Monocular Event Based 6D Pose Estimation for Space Application](https://doi.org/10.5281/zenodo.13885633) — *Joint European Space Agency SPAICE Conference / IAA Conference on AI in and for Space (SPAICE)*
- **2024** · [Test-Time Certifiable Self-Supervision to Bridge the Sim2Real Gap in Event-Based Satellite Pose Estimation](https://doi.org/10.1109/IROS58592.2024.10802404) — *IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*
- **2023** · [Towards Bridging the Space Domain Gap for Satellite Pose Estimation using Event Sensing](https://doi.org/10.1109/icra48891.2023.10160531) — *IEEE International Conference on Robotics and Automation (ICRA)*

<a id="structure-motion"></a>

### Joint Estimation of 3D Object Structure and Motion

> Methods that use multi-view event observations and feature associations to reconstruct an object’s 3D shape and estimate its motion jointly.

- **2026** · [Event-only framework for simultaneous localization and mapping in space using Gaussian splatting](https://doi.org/10.82124/ceas-gnc-2026-017) — *CEAS Conference on Guidance, Navigation and Control (EuroGNC)*
- **2025** · [Event-based Spinning Object SLAM](https://openaccess.thecvf.com/content/ICCV2025W/NeVi/html/Elms_Event-based_Spinning_Object_SLAM_ICCVW_2025_paper.html) — *IEEE/CVF International Conference on Computer Vision (ICCV) Workshops — NeVi*
- **2025** · [EvSat3D: Satellite Pose Estimation and 3D Reconstruction With Event Camera](https://doi.org/10.1109/access.2025.3589506) — *IEEE Access*
- **2025** · [Stereo Event-Based, 6-DOF Pose Tracking for Uncooperative Spacecraft](https://doi.org/10.1109/tgrs.2025.3530915) — *IEEE Transactions on Geoscience and Remote Sensing (TGRS)*
- **2024** · [Event-based Structure-from-Orbit](https://openaccess.thecvf.com/content/CVPR2024/html/Elms_Event-based_Structure-from-Orbit_CVPR_2024_paper.html) — *IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)*

<a id="attitude"></a>

### Observing-Platform Attitude and Angular Rate Estimation

> Star detection, star pattern identification, star tracking and attitude determination for estimating the observing platform’s own attitude and angular rate.

- **2026** · [A Sensor Fusion Approach for Deep-Space Angle-Only Navigation Using sCMOS and Event-Based Camera](https://doi.org/10.1109/rast69551.2026.11672526) — *International Conference on Recent Advances in Air and Space Technologies (RAST)*
- **2026** · [Spacecraft angular rate estimation via event-based camera sensing](https://doi.org/10.1016/j.asr.2026.01.079) — *Advances in Space Research (ASR)*
- **2026** · [Towards fully neuromorphic star tracking for spacecraft jitter mitigation](https://doi.org/10.1016/j.actaastro.2026.08.001) — *Acta Astronautica*
- **2026** · [高动态事件星点椭圆拟合质心提取](https://doi.org/10.37188/OPE.20263411.1708) — *Optics and Precision Engineering*
- **2025** · [EBS-EKF: Accurate and High Frequency Event-based Star Tracking](https://arxiv.org/abs/2503.20101) — *IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)*
- **2025** · [Fully Neuromorphic Star Tracking for Spacecraft Jitter Mitigation](https://doi.org/10.52202/083082-0075) — *IAF Space Communications and Navigation Symposium*
- **2025** · [High Frequency, High Accuracy Pointing Onboard Nanosats Using Neuromorphic Event Sensing and Piezoelectric Actuation](https://doi.org/10.1007/s40295-025-00483-w) — *The Journal of the Astronautical Sciences*
- **2025** · [Quantifying Accuracy of an Event-Based Star Tracker via Earth's Rotation](https://openaccess.thecvf.com/content/ICCV2025W/NeVi/html/Melamed_Quantifying_Accuracy_of_an_Event-Based_Star_Tracker_via_Earths_Rotation_ICCVW_2025_paper.html) — *IEEE/CVF International Conference on Computer Vision (ICCV) Workshops — NeVi*
- **2025** · [事件星敏感器的逆光干扰抑制方法](https://cnki.istiz.org.cn/kcms/detail/detail.aspx?dbcode=CJFD&dbname=CJFD2025&filename=ZGXJ202511004) — *Journal of Chinese Inertial Technology*
- **2024** · [Neuromorphic star tracking using Monte Carlo localization](https://digitalcommons.usu.edu/smallsat/2024/all2024/133/) — *Small Satellite Conference (SmallSat)*
- **2023** · [Asynchronous Kalman Filter for Event-Based Star Tracking](https://doi.org/10.1007/978-3-031-25056-9_5) — *European Conference on Computer Vision (ECCV) Workshops*
- **2023** · [High Frequency, High Accuracy Pointing onboard Nanosats using Neuromorphic Event Sensing and Piezoelectric Actuation](https://doi.org/10.64861/TWKL8004) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2022** · [基于事件的高动态星敏感器星点提取方法](https://doi.org/10.3788/gzxb20225109.0912003) — *Acta Photonica Sinica*
- **2020** · [Event-based Star Tracking via Multiresolution Progressive Hough Transforms](https://openaccess.thecvf.com/content_WACV_2020/html/Bagchi_Event-based_Star_Tracking_via_Multiresolution_Progressive_Hough_Transforms_WACV_2020_paper.html) — *IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)*
- **2019** · [Star Tracking Using an Event Camera](https://arxiv.org/abs/1812.02895) — *IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) Workshops — EventVision*

<a id="datasets"></a>

<a id="simulation"></a>

<a id="ground-orbit-data"></a>

<a id="laboratory-simulation"></a>

<a id="benchmarks"></a>

## Data and Benchmarks

> Ground-based, in-orbit, laboratory and synthetic event data for space situational awareness, along with generation methods, evaluation metrics and benchmark platforms.

<a id="data-benchmarks"></a>

- **2026** · [Event Camera Datasets for Lunar Descent and Proximity Operations Trajectories](https://ntrs.nasa.gov/citations/20260006182) — *AAS/AIAA Astrodynamics Specialist Conference*
- **2026** · [Event-Based Spacecraft Representation Using Inter-Event-Interval Adaptive Time Surfaces](https://doi.org/10.2514/6.2026-2447) — *AIAA Science and Technology Forum and Exposition (AIAA SciTech)*
- **2026** · [Event-Based Star Tracking Under Spacecraft Jitter: The e-STURT Dataset](https://doi.org/10.1109/taes.2026.3653351) — *IEEE Transactions on Aerospace and Electronic Systems (TAES)*
- **2026** · [NEBULA: A Neuromorphic Simulator for Space-Based Space Domain Awareness](https://doi.org/10.64861/VTPN8548) — *Advanced Maui Optical and Space Surveillance Technologies Conference (AMOS)*
- **2026** · [Sun-E: Dataset and Benchmark for Event-Based Sun Sensing](https://openaccess.thecvf.com/content/WACV2026/html/Dolan_Sun-E_Dataset_and_Benchmark_for_Event-Based_Sun_Sensing_WACV_2026_paper.html) — *IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)*
- **2024** · [Noise Filtering Benchmark for Neuromorphic Satellites Observations](https://arxiv.org/abs/2411.11233) — *arXiv*
- **2024** · [Real-time event-based sensor simulation for space applications](https://seal.ae.gatech.edu/sites/default/files/2024-09/MartinIain.pdf) — *4th Space Imaging Workshop*
- **2024** · [SPADES: A Realistic Spacecraft Pose Estimation Dataset using Event Sensing](https://doi.org/10.1109/icra57147.2024.10611231) — *IEEE International Conference on Robotics and Automation (ICRA)*
- **2024** · [Towards event-based satellite docking: a photometrically accurate low-earth orbit hardware simulation](https://roboticimaging.org/Papers/munasinghe2024towards.pdf) — *IEEE International Conference on Robotics and Automation (ICRA) Workshops — HERMES2*

<a id="contributing"></a>

## Contributing

Suggest papers, resources or corrections through issues and pull requests.

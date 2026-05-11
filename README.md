# MAIRA-CratePlacer: Dual-Model Vision System for Robotic Bottle Pick-and-Place

A vision-guided pick-and-place pipeline deployed on the Neura Robotics MAIRA robotic arm, capable of autonomously detecting bottles, identifying empty slots within a crate, and executing precise placement using the arm's integrated wrist camera.
Overview
This system uses a dual-model detection architecture to handle two distinct perception tasks:

Bottle detection – locating the target object for grasping
Crate and empty slot detection – identifying the exact placement position within the crate

The models are trained on custom datasets of various bottle types and crate configurations, making the pipeline robust to real-world variation in object appearance and crate layouts.
Pipeline
Camera Feed 
           → Bottle Detection (YOLO26) → Grasp Pose Estimation
           → Crate & Slot Detection (YOLOv8) → Target Placement Coordinate
           → MAIRA Arm Execution via Neura SDK
Key Features

Dual YOLO architecture — YOLO26 or bottle detection, YOLOv8 for crate and empty slot localization
Hand-eye calibration — performed using the MAIRA arm's built-in wrist camera for accurate camera-to-robot-frame transformation
Custom-trained models — trained on diverse bottle and crate image datasets for generalization
Slot-aware placement — system infers empty crate slots and computes target coordinates for collision-free bottle placement
Neura SDK integration — motion execution handled natively through the MAIRA robot interface

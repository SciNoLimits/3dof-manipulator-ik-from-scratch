# Inverse Kinematics of a 3-DOF Robotic Manipulator

Implementation and comparison of numerical inverse kinematics methods for a 3-DOF revolute robotic manipulator using Python, Jupyter Notebook, and ROS 2.

The project focuses on understanding the mathematical foundations of robot kinematics, implementing numerical IK algorithms from scratch, and validating the results using robotics libraries and ROS 2 simulation.

## Project Objectives

- Design a 3-DOF revolute robotic manipulator.
- Define its Denavit–Hartenberg (DH) parameters.
- Implement Forward Kinematics (FK) mathematically using Python.
- Implement numerical Inverse Kinematics (IK) algorithms.
- Compare convergence behavior, accuracy, and computational time.
- Validate numerical solutions using Peter Corke's Robotics Toolbox for Python.
- Recreate the same manipulator in ROS 2 using URDF.
- Verify forward kinematics using RViz and TF2.
- Eventually implement the kinematics algorithms in ROS 2 using C++.

## Project Development Phases

### Phase 1: Python and Jupyter Notebook

The first phase focuses on understanding and implementing the mathematical foundations of robot kinematics.

**1. Robot Modeling**
- Select a 3-DOF revolute manipulator.
- Define DH parameters.
- Establish coordinate frames.
- Derive individual homogeneous transformation matrices.
- Calculate the complete Forward Kinematics transformation.

**2. Numerical Inverse Kinematics**

Implement the following numerical methods:

- Newton–Raphson Method
- Pseudo-Inverse Jacobian Method
- Levenberg–Marquardt Method

Analyze their convergence behavior using:
- Number of iterations.
- Position error.
- Convergence tolerance.
- Computational time.
- Sensitivity to initial joint configurations.

**3. Robotics Toolbox Validation**

Use Peter Corke's Robotics Toolbox for Python to:
- Build the same robot model.
- Calculate Forward Kinematics.
- Compute Inverse Kinematics using available toolbox methods.
- Compare the results against custom implementations.

### Phase 2: ROS 2 and C++

Recreate the same robotic manipulator in ROS 2.

**1. Robot Description**
- Generate a URDF model using the selected DH parameters.
- Define links, joints, origins, and joint limits.
- Configure the robot description and visualization.

**2. Forward Kinematics Validation**
- Load the robot in RViz.
- Use Joint State Publisher to control joint configurations.
- Understand the TF2 transformation pipeline.
- Compare the end-effector pose against the Python implementation.

**3. C++ Implementation**
- Implement numerical IK algorithms using C++.
- Integrate the algorithms into ROS 2.
- Validate the results against the Python implementation.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python, C++ |
| Mathematical Computing | NumPy, SciPy |
| Visualization | Matplotlib |
| Development Environment | Jupyter Notebook |
| Robotics Library | Peter Corke Robotics Toolbox for Python |
| Robot Description | URDF |
| Robotics Middleware | ROS 2 Jazzy |
| Visualization | RViz2 |
| Coordinate Transformations | TF2 |
| Build System | CMake, colcon |

## Repository Structure

```text
3dof-manipulator-ik-from-scratch/
│
├── notebooks/
│   ├── 01_robot_model_and_dh.ipynb
│   ├── 02_forward_kinematics.ipynb
│   ├── 03_jacobian_derivation.ipynb
│   ├── 04_newton_raphson_ik.ipynb
│   ├── 05_pseudoinverse_ik.ipynb
│   ├── 06_levenberg_marquardt_ik.ipynb
│   ├── 07_ik_comparison.ipynb
│   └── 08_robotics_toolbox_validation.ipynb
|
│── results/
│
├── ros2_ws/
│   └── src/
│       └── three_dof_robot/
│           ├── urdf/
│           ├── launch/
│           ├── config/
│           ├── include/
│           └── src/
│
├── docs/
│   ├── robot_model.md
│   ├── mathematical_derivations.md
│   └── ros2_kinematics_pipeline.md
│
└── README.md
```

## Expected Results

At the end of this project, the following results should be available:

1. A mathematically defined 3-DOF robotic manipulator.
2. A complete Python implementation of Forward Kinematics.
3. Three numerical Inverse Kinematics implementations.
4. A comparison of numerical IK convergence behavior.
5. Validation against Peter Corke's Robotics Toolbox.
6. A URDF representation of the same manipulator.
7. Forward Kinematics visualization and verification in RViz2.
8. A C++ implementation integrated with ROS 2.

## Development Philosophy

The project follows a mathematics-first approach.

All fundamental kinematics calculations will initially be implemented and understood using Python without relying on pre-built robotics functions.

Robotics libraries will only be introduced after the corresponding mathematical concepts have been implemented independently.

Once the Python implementation is validated, the same concepts will be transferred to ROS 2 using C++.

---

**Project Status:** Phase 1 – Python and Jupyter Notebook (In Progress)

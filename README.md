# Robotics Arm Pick and Place & Simulation

An advanced, multi-part robotics engineering project covering physical robotic control, computer vision integration, object handover protocols between multiple robot arms, and dynamic trajectory simulations.

---

## 📽️ Project Demonstration Video
> [!IMPORTANT]
> To comply with GitHub's strict **100 MB single-file upload limit**, the high-resolution demonstration video (`Final_Project_Demonstration.mp4`, **372.8 MB**) is excluded from this Git repository.
> 
> You can view or download the full project demonstration video here:
> * **[Click here to watch the demonstration video (Google Drive / YouTube Link)]** *(Please paste your shared link here!)*

---

## Repository Structure

### 🦾 Part A: Robotic Arm Control & Handover (`Robotics_Arm_Part_A/`)
Focuses on firmware development, sensor integration, and kinematics for 6-DOF robotic manipulators.
* **Task 1: Pre-programmed Pick and Place**: Hardcoded joint trajectory paths for pick-and-place cycles.
* **Task 2: Camera-Assisted Pick and Place**: Integration of OpenCV and Aruco marker detection libraries in Python to dynamically detect object coordinates and guide the manipulator.
* **Task 3: Dynamic Handover**: Orchestrated real-time object handover protocol between two separate robotic arms.
  * `Task_3_Handover_Robot_1/`: Firmware and control loops for the primary arm.
  * `Task_3_Handover_Robot_2/`: Firmware and synchronization loops for the secondary receiver arm.
* **Documentation**:
  * **[Part_A_Technical_Report.pdf](file:///c:/Users/saval/OneDrive/Desktop/Acad/All%20project%20folder%20-%20Copy/Robotics_Arm_Pick_and_Place/Robotics_Arm_Part_A/Part_A_Technical_Report.pdf)**: Complete mathematical derivations, kinematics analyses, and control loops.
  * **[User_Manual.pdf](file:///c:/Users/saval/OneDrive/Desktop/Acad/All%20project%20folder%20-%20Copy/Robotics_Arm_Pick_and_Place/Robotics_Arm_Part_A/User_Manual.pdf)**: User instructions to configure, calibrate, and execute the physical arm routines.

### 📊 Part B: Trajectory Simulation & Kinematics (`Robotics_Arm_Part_B/`)
Focuses on workspace simulations, mathematical modeling, and trajectory planning in MATLAB.
* **[Trajectory_Simulation.m](file:///c:/Users/saval/OneDrive/Desktop/Acad/All%20project%20folder%20-%20Copy/Robotics_Arm_Pick_and_Place/Robotics_Arm_Part_B/Trajectory_Simulation.m)**: MATLAB simulation plotting spatial coordinate curves and acceleration profiles.
* **[Part_B_Technical_Report.pdf](file:///c:/Users/saval/OneDrive/Desktop/Acad/All%20project%20folder%20-%20Copy/Robotics_Arm_Pick_and_Place/Robotics_Arm_Part_B/Part_B_Technical_Report.pdf)**: Detailed reports on trajectory findings, dynamic joint constraints, and simulation curves.
* **[Part_B_Simulation_Video.mp4](file:///c:/Users/saval/OneDrive/Desktop/Acad/All%20project%20folder%20-%20Copy/Robotics_Arm_Pick_and_Place/Robotics_Arm_Part_B/Part_B_Simulation_Video.mp4)**: Simulation rendering capture (fully tracked under Git, under the 100MB limit).

---

## Prerequisites & Execution
1. **Part A Firmware**: Compile and upload `.ino` files using the Arduino IDE.
2. **Camera-Assisted Tracking**: Install prerequisites (`pip install opencv-python numpy`) and execute the Python tracking scripts.
3. **Part B Simulation**: Open `Trajectory_Simulation.m` in MATLAB and run the script to view dynamic joint plots.

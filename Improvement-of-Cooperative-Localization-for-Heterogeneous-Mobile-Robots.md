| Field               | Entry |
|---------------------|-------|
| **Title and Citation** | Improvement of Cooperative Localization for Heterogeneous Mobile Robots. Karcı, E.O.; Kangal, A.M.; Öncü, S. *Drones* 2025, 9, 507. https://doi.org/10.3390/drones9070507 |
| **Objectives**        | To improve localization accuracy when different robots (a drone and a ground vehicle) work together by using sensor fusion with the Extended Kalman Filter. |
| **Data/Methods**      | - Sensors: GPS, IMU, camera odometry <br> - Sensor fusion with Extended Kalman Filter (EKF) <br> - Simulations in ROS and Gazebo <br> - Path following with PID controllers <br> - Compared results with and without GPS |
| **Results & Performances** | - EKF improved accuracy compared to raw sensor data <br> - GPS + EKF gave better results than EKF alone <br> - Robots followed paths (circle, hexagon, 8-shape, line) with lower error <br> - Simulation showed smaller errors than real tests |
| **Future Scope**      | - Test with fully autonomous drone flights <br> - Use in outdoor and GPS-denied environments <br> - Add AI for smarter coordination between robots |
| **Notes/Keywords**    | cooperative localization, heterogeneous robots, UAV, UGV, Extended Kalman Filter, ROS, sensor fusion, navigation |
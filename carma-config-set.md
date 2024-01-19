```
bash: /opt/ros/foxy/setup.bash: No such file or directory
bash: /opt/ros/foxy/setup.bash: No such file or directory
(base) 11:33:10 rancs@rancs-focal ~ $ sudo carma start all
[sudo] password for rancs: 
/usr/bin/carma: line 599: return: can only `return' from a function or sourced script
Starting CARMA background processes...
Pulling web-ui (usdotfhwastoldev/carma-web-ui:carma-system-4.4.0)...
ERROR: manifest for usdotfhwastoldev/carma-web-ui:carma-system-4.4.0 not found: manifest unknown: manifest unknown
Starting CARMA Platform foreground processes...
WARNING: The CYCLONEDDS_URI variable is not set. Defaulting to a blank string.
WARNING: Found orphan containers (carma-mock-gnss-driver, carma-mock-lightbar-driver, carma-mock-lidar-driver, carma-mock-imu-driver, carma-mock-roadway-sensor-driver, carma-srx-controller-driver, carma-mock-can-driver, carma-mock-radar-driver, carma-mock-comms-driver) for this project. If you removed or renamed this service in your compose file, you can run this command with the --remove-orphans flag to clean it up.
Pulling roscore (usdotfhwastoldev/carma-base:carma-system-4.4.3)...
ERROR: manifest for usdotfhwastoldev/carma-base:carma-system-4.4.3 not found: manifest unknown: manifest unknown
(base) 11:33:30 rancs@rancs-focal ~ $ 
```
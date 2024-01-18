Follow the confluence pages on installing prerequisites first and stop on the VS Code section before `curl` is ran to clone CARMA platform.

First, we need to make a working directory for our code and then clone the CARMA platform and its dependencies. For convention, we will place it under the home folder and call it `carma_ws`.
```
cd ~/carma_ws_tag
curl -L https://raw.githubusercontent.com/rancslab/carma-platform-stable/main/carma-platform.repos | vcs import
code ~/carma_ws_tag
```

Next, we will manually build CARMA and its core dependencies. Building the Docker images may take a few minutes.
```
cd ~/carma_ws_tag/src/carma-config/
git checkout origin/detached

cd ~/carma_ws_tag/src/carma-base/docker
git checkout tags/carma-system-4.4.3
sudo ./build-image.sh -d
cd ../../autoware.ai/docker
sudo ./build-image.sh -d
cd ../../carma-platform/docker
chmod +x build-image.sh
sudo ./build-image.sh -d
cd ../../carma-web-ui/docker
git checkout tags/carma-system-4.4.0
sudo ./build-image.sh -d

cd ~/carma_ws_tag/src/dataspeed_can_driver/docker
sudo ./build-image.sh -d
cd ~/carma_ws_tag/src/dataspeed_controller_driver/docker
sudo ./build-image.sh -d
cd ~/carma_ws_tag/src/ouster_lidar_driver/docker
sudo ./build-image.sh -d

```

Trouble Shooting
- For error `sudo: ./build-image.sh: command not found`, run `chmod +x build-image.sh` and then rerun the shell file.

CARMA expects certain information about the vehicle configuration and calibration in the `/opt/carma/vehicle` directory. This information is already version controlled in our [`carma-config` repository](https://github.com/rancslab/carma-config) and was cloned as a part of the `curl`. Thus, we shall symlink the expected folder locations to the cloned repository. Replace `ford_fusion_2016` with the proper folder name for the vehicle.
```
ln -s /home/rancs/carma_tag/src/carma-config/ford_fusion_2016 /opt/carma/vehicle/config
ln -s /home/rancs/carma_tag/src/carma-config/ford_fusion_2016_calibration /opt/carma/vehicle/calibration
```

In an incognito tab go to `localhost` to open the CARMA Web UI, then run `sudo carma start all` in the terminal.
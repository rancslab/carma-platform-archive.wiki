(base) 11:57:35 rancs@rancs-focal ~/carma_ws_tag/src/carma-base/docker ((HEAD detached at carma-system-4.4.3)) $ git checkout tags/carma-system-4.4.3
HEAD is now at 9c76f72 Merge Release/k900-xil into master (#176)
(base) 11:57:35 rancs@rancs-focal ~/carma_ws_tag/src/carma-base/docker ((HEAD detached at carma-system-4.4.3)) $ sudo ./build-image.sh -d
[sudo] password for rancs: 
Sorry, try again.
[sudo] password for rancs: 
+ USERNAME=usdotfhwastol
++ git rev-parse --abbrev-ref HEAD
+ BRANCH=HEAD
++ dirname ./build-image.sh
+ cd .
+++ git rev-parse --show-toplevel
++ basename /home/rancs/carma_ws_tag/src/carma-base
+ IMAGE=carma-base
+ echo ''

+ echo '##### carma-base Docker Image Build Script #####'
##### carma-base Docker Image Build Script #####
+ echo ''

+ [[ 1 -gt 0 ]]
+ arg=-d
+ case $arg in
+ USERNAME=usdotfhwastoldev
+ COMPONENT_VERSION_STRING=develop
+ shift
+ [[ 0 -gt 0 ]]
+ [[ -z develop ]]
+ echo 'Building docker image for carma-base version: develop'
Building docker image for carma-base version: develop
+ echo 'Final image name: usdotfhwastoldev/carma-base:develop'
Final image name: usdotfhwastoldev/carma-base:develop
+ cd ..
++ git rev-parse --short HEAD
++ date -u +”%Y-%m-%dT%H:%M:%SZ”
+ docker build --network=host --no-cache -t usdotfhwastoldev/carma-base:develop --build-arg VERSION=develop --build-arg VCS_REF=9c76f72 --build-arg BUILD_DATE=”2024-01-19T16:57:40Z” .
[+] Building 366.1s (10/11)                                                                                                                                             docker:defaultt
[+] Building 366.3s (11/11) FINISHED                                                                                                                                    docker:defaults
 => [internal] load .dockerignore                                                                                                                                                 0.0ss
 => => transferring context: 2B                                                                                                                                                   0.0ss
 => [internal] load build definition from Dockerfile                                                                                                                              0.0ss
 => => transferring dockerfile: 11.85kB                                                                                                                                           0.0ss
 => [internal] load metadata for docker.io/nvidia/cudagl:11.2.0-devel-ubuntu20.04                                                                                                 0.8ss
 => [auth] nvidia/cudagl:pull token for registry-1.docker.io                                                                                                                      0.0ss
 => CACHED [1/6] FROM docker.io/nvidia/cudagl:11.2.0-devel-ubuntu20.04@sha256:157277819d23360c6addc181c9a3ca3a67d784de8c0b50beb1d9470c7c84ec17                                    0.0ss
 => [internal] load build context                                                                                                                                                 0.0ss
 => => transferring context: 14.19kB                                                                                                                                              0.0ss
 => [2/6] RUN useradd -m carma &&         echo "carma:carma" | chpasswd &&         usermod --shell /bin/bash carma &&         usermod -aG sudo carma &&         mkdir -p /etc/su  0.1ss
 => [3/6] COPY --chown=carma package.xml /home/carma/.base-image/workspace/src/carma_base/                                                                                        0.0ss
 => [4/6] COPY --chown=carma entrypoint.sh init-env.sh /home/carma/.base-image/                                                                                                   0.0ss
 => [5/6] COPY --chown=carma ./code_coverage /home/carma/.ci-image/engineering_tools/code_coverage                                                                                0.0ss
 => CANCELED [6/6] RUN sed -i 's|http://archive.ubuntu.com|http://us.archive.ubuntu.com|g' /etc/apt/sources.list &&         apt-key adv --keyserver 'hkp://keyserver.ubuntu.co  365.4s 
ERROR: failed to solve: Canceled: context canceled
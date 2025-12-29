**Version:** 2.0  
**Last Updated:** Nov 2025  
**Platform:** NVIDIA Jetson (Orin Series) / Ubuntu 20.04 ARM64

This comprehensive guide addresses common issues encountered when building, deploying, and running the Advantech container.

## Table of Contents

1. [Docker and Docker Compose Issues](#1-docker-and-docker-compose-issues)
   - [Issue 1.1: Docker Compose Command Not Found](#issue-11-docker-compose-command-not-found)
   - [Issue 1.2: Docker Service Not Running](#issue-12-docker-service-not-running)
   - [Issue 1.3: Docker Daemon Configuration Issues](#issue-13-docker-daemon-configuration-issues)
2. [Build Script Issues](#2-build-script-issues)
   - [Issue 2.1: Build Script Permission Denied](#issue-21-build-script-permission-denied)
   - [Issue 2.2: X11 Environment Variables Not Set](#issue-22-x11-environment-variables-not-set)
   - [Issue 2.3: Required Directories Not Created](#issue-23-required-directories-not-created)
   - [Issue 2.4: Docker Compose File Not Found](#issue-24-docker-compose-file-not-found)
3. [Container Execution Issues](#3-container-execution-issues)
   - [Issue 3.1: Container Fails to Start](#issue-31-container-fails-to-start)
   - [Issue 3.2: Container Runs But Can't Execute Commands](#issue-32-container-runs-but-cant-execute-commands)
   - [Issue 3.3: Container Networking Issues](#issue-33-container-networking-issues)
   - [Issue 3.4: Container Resource Exhaustion](#issue-34-container-resource-exhaustion)
4. [X11 Display and GUI Issues](#4-x11-display-and-gui-issues)
   - [Issue 4.1: Cannot Open Display](#issue-41-cannot-open-display)
   - [Issue 4.2: X11 Connection Refused](#issue-42-x11-connection-refused)
   - [Issue 4.3: Display Works But Window Not Visible](#issue-43-display-works-but-window-not-visible)
   - [Issue 4.4: OpenCV Display Issues](#issue-44-opencv-display-issues)
5. [NVIDIA GPU and CUDA Issues](#5-nvidia-gpu-and-cuda-issues)
   - [Issue 5.1: NVIDIA Runtime Not Found](#issue-51-nvidia-runtime-not-found)
   - [Issue 5.2: GPU Not Visible Inside Container](#issue-52-gpu-not-visible-inside-container)
   - [Issue 5.3: CUDA Library Mismatch](#issue-53-cuda-library-mismatch)
   - [Issue 5.4: CUDA Out of Memory](#issue-54-cuda-out-of-memory)
6. [GStreamer and Hardware Acceleration Issues](#6-gstreamer-and-hardware-acceleration-issues)
   - [Issue 6.1: GStreamer Warnings on Startup](#issue-61-gstreamer-warnings-on-startup)
   - [Issue 6.2: Hardware Video Decoding Not Working](#issue-62-hardware-video-decoding-not-working)
   - [Issue 6.3: GStreamer Pipeline Creation Fails](#issue-63-gstreamer-pipeline-creation-fails)
   - [Issue 6.4: Video Encoding Performance Issues](#issue-64-video-encoding-performance-issues)
7. [Model Download and Import Issues](#7-model-download-and-import-issues)
   - [Issue 7.1: Model Download Fails](#issue-71-model-download-fails)
   - [Issue 7.2: Model Import Errors](#issue-72-model-import-errors)
   - [Issue 7.3: Model Compatibility Issues](#issue-73-model-compatibility-issues)
   - [Issue 7.4: Custom Model Loading Issues](#issue-74-custom-model-loading-issues)
8. [Performance and Memory Issues](#8-performance-and-memory-issues)
   - [Issue 8.1: Low Inference FPS](#issue-81-low-inference-fps)
   - [Issue 8.2: Memory Leaks During Long Processing](#issue-82-memory-leaks-during-long-processing)
   - [Issue 8.3: CPU Bottleneck](#issue-83-cpu-bottleneck)
   - [Issue 8.4: Disk I/O Bottleneck](#issue-84-disk-io-bottleneck)
   - [Issue 8.5: Memory Exhaustion](#issue-85-memory-exhaustion)
   - [Issue 8.6: Ollama Model Unloaded After Idle Period](#issue-86-ollama-model-unloaded-after-idle-period)
9. [Network and Connectivity Issues](#9-network-and-connectivity-issues)
   - [Issue 9.1: Container Cannot Access Internet](#issue-91-container-cannot-access-internet)
   - [Issue 9.2: Slow Download Speeds](#issue-92-slow-download-speeds)
   - [Issue 9.3: Port Conflicts](#issue-93-port-conflicts)
10. [Permission and Access Issues](#10-permission-and-access-issues)
    - [Issue 10.1: Permission Denied Errors](#issue-101-permission-denied-errors)
    - [Issue 10.2: File Access Issues Inside Container](#issue-102-file-access-issues-inside-container)
    - [Issue 10.3: Device Access Denied](#issue-103-device-access-denied)
11. [Additional Debugging Tools](#additional-debugging-tools)
    - [System Information Collection](#system-information-collection)
    - [Container Health Check](#container-health-check)
12. [Third-Party Software Support Matrix](#third-party-software-support-matrix)
13. [Advantech-Specific Support](#advantech-specific-support)
14. [Getting Additional Help](#getting-additional-help)
15. [Preventive Maintenance](#preventive-maintenance)

---

## 1. Docker and Docker Compose Issues

> **⚠️ Important Notice**: Docker and Docker Compose are third-party software maintained by Docker, Inc. This section provides quick reference commands, but for comprehensive troubleshooting, official support, and the most up-to-date information, please refer to:
> 
> - **[Docker Official Documentation](https://docs.docker.com/)**
> - **[Docker Installation Guide](https://docs.docker.com/engine/install/ubuntu/)**
> - **[Docker Compose Documentation](https://docs.docker.com/compose/)**
> - **[Docker Community Forums](https://forums.docker.com/)**
> - **[Docker GitHub Issues](https://github.com/docker/docker-ce/issues)**
> 
> Advantech is not responsible for Docker installation, configuration, or compatibility issues. Please contact Docker support for Docker-specific problems.

### Issue 1.1: Docker Compose Command Not Found

**Symptoms:**
```bash
$ docker-compose --version
Command 'docker-compose' not found
```

**Root Cause:**  
Docker Compose is not installed or the path is not configured correctly.

**Reference**: [Docker Compose Installation Guide](https://docs.docker.com/compose/install/)

**Solutions:**

**Option A: Install Docker Compose V2 (Recommended)**
```bash
# Update package lists
sudo apt-get update

# Install Docker Compose plugin
sudo apt-get install docker-compose-plugin

# Verify installation
docker compose version
```

**Option B: Install Docker Compose V1 (Legacy)**
```bash
# Download Docker Compose binary
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" \
    -o /usr/local/bin/docker-compose

# Make it executable
sudo chmod +x /usr/local/bin/docker-compose

# Verify installation
docker-compose --version
```

**Option C: Complete Docker Installation**

> **📘 See**: [Docker Engine Installation Guide](https://docs.docker.com/engine/install/ubuntu/) for detailed platform-specific instructions.

```bash
# Remove old Docker installations
sudo apt-get remove docker docker-engine docker.io containerd runc

# Install prerequisites
sudo apt-get update
sudo apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# Add Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Set up the repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine and Compose
sudo apt-get update
sudo apt-get install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin

# Verify installation
docker --version
docker compose version
```

**Verification:**
```bash
# Test Docker
docker run hello-world

# Test Docker Compose
docker compose version
```

**If issues persist**: Consult [Docker Installation Troubleshooting](https://docs.docker.com/engine/install/troubleshoot/)

### Issue 1.2: Docker Service Not Running

**Symptoms:**
```bash
Cannot connect to the Docker daemon at unix:///var/run/docker.sock
```

**Root Cause:**  
Docker daemon is not running or not properly configured.

**Reference**: [Docker Daemon Documentation](https://docs.docker.com/config/daemon/)

**Solution:**
```bash
# Check Docker service status
sudo systemctl status docker

# Start Docker service
sudo systemctl start docker

# Enable Docker to start on boot
sudo systemctl enable docker

# Verify Docker is running
docker ps
```

**If Docker fails to start:**
```bash
# Check Docker logs
sudo journalctl -u docker.service -n 50 --no-pager

# Reset Docker service
sudo systemctl daemon-reload
sudo systemctl restart docker

# Check containerd
sudo systemctl status containerd
sudo systemctl restart containerd
```

**For persistent issues**: See [Docker Service Troubleshooting](https://docs.docker.com/engine/daemon/troubleshoot/)

### Issue 1.3: Docker Daemon Configuration Issues

**Symptoms:**
```bash
Error response from daemon: failed to create shim task
```

**Root Cause:**  
Docker daemon configuration conflicts or corrupted data.

**Reference**: [Docker Daemon Configuration](https://docs.docker.com/config/daemon/)

**Solution:**
```bash
# Stop Docker
sudo systemctl stop docker

# Clear Docker data (WARNING: This removes all containers and images)
sudo rm -rf /var/lib/docker

# Restart Docker
sudo systemctl start docker

# Pull container again
docker compose up -d
```

**For configuration issues:**
```bash
# Edit Docker daemon configuration
sudo nano /etc/docker/daemon.json

# Add/update with the following content:
{
  "runtimes": {
    "nvidia": {
      "path": "nvidia-container-runtime",
      "runtimeArgs": []
    }
  },
  "default-runtime": "nvidia",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}

# Restart Docker
sudo systemctl restart docker
```

**Additional Resources**:
- [Docker Daemon Configuration Reference](https://docs.docker.com/engine/reference/commandline/dockerd/)
- [Docker Runtime Configuration](https://docs.docker.com/config/containers/resource_constraints/)

---

## 2. Build Script Issues

### Issue 2.1: Build Script Permission Denied

**Symptoms:**
```bash
$ ./build.sh
bash: ./build.sh: Permission denied
```

**Root Cause:**  
Build script doesn't have execute permissions.

**Solution:**
```bash
# Add execute permission
chmod +x build.sh

# Verify permissions
ls -la build.sh

# Run the script
./build.sh
```

### Issue 2.2: X11 Environment Variables Not Set

**Symptoms:**
```bash
Error: DISPLAY environment variable not set
Warning: xhost command not found
```

**Root Cause:**  
X11 server is not properly configured or running.

**Solution:**
```bash
# Check if X11 is running
echo $DISPLAY

# If empty, set DISPLAY variable
export DISPLAY=:0

# Verify X11 server
xdpyinfo | grep "name of display"

# If xhost is not found, install it
sudo apt-get install -y x11-xserver-utils

# Allow Docker to access X server
xhost +local:docker

# Create X authentication file
rm -rf /tmp/.docker.xauth
touch /tmp/.docker.xauth
xauth nlist $DISPLAY | sed -e 's/^..../ffff/' | xauth -f /tmp/.docker.xauth nmerge -
chmod 644 /tmp/.docker.xauth

# Verify
ls -la /tmp/.docker.xauth
```

**For headless systems (SSH):**
```bash
# Install Xvfb (virtual framebuffer)
sudo apt-get install -y xvfb

# Start virtual display
Xvfb :99 -screen 0 1024x768x24 &
export DISPLAY=:99

# Run build script
./build.sh
```

### Issue 2.3: Required Directories Not Created

**Symptoms:**
```bash
Error: Cannot create directory 'src': File exists
Warning: mkdir: cannot create directory
```

**Root Cause:**  
Directory creation conflicts or permission issues.

**Solution:**
```bash
# Check existing directories
ls -la

# Remove conflicting files (if they exist)
rm -f src models data results

# Create directories manually with proper permissions
mkdir -p src models data results diagnostics
chmod 755 src models data results diagnostics

# Verify
ls -la

# Run build script
./build.sh
```

### Issue 2.4: Docker Compose File Not Found

**Symptoms:**
```bash
Error: no configuration file provided: not found
```

**Root Cause:**  
`docker-compose.yml` is missing or in wrong location.

**Solution:**
```bash
# Check if file exists
ls -la docker-compose.yml

# If missing, you need to restore it from repository
# Verify you're in the correct directory
pwd

# Should be in Advantech-YOLO-Vision-Applications directory
cd Advantech-YOLO-Vision-Applications

# Check if docker-compose.yml exists
cat docker-compose.yml
```

---

## 3. Container Execution Issues

### Issue 3.1: Container Fails to Start

**Symptoms:**
```bash
Error response from daemon: failed to create shim task
Container exits immediately
```

**Root Cause:**  
Runtime configuration issues or resource constraints.

**Solution:**
```bash
# Check Docker logs
docker logs advantech-yolo-vision

# Check system resources
df -h  # Disk space
free -h  # Memory
jtop  # GPU status

# Ensure sufficient resources
# Minimum: 10GB disk space, 4GB free RAM

# Remove existing container
docker rm -f advantech-yolo-vision

# Restart Docker service
sudo systemctl restart docker

# Start container again
./build.sh
```

**If container still fails:**
```bash
# Pull image manually
docker pull edgesync.azurecr.io/advantech/advantech-yolo-vision-applications:1.5.0-Ubuntu20.04-ARM

# Check image integrity
docker images | grep advantech-yolo-vision

# Try starting with verbose logging
docker compose up -d --verbose
```

### Issue 3.2: Container Runs But Can't Execute Commands

**Symptoms:**
```bash
$ docker exec -it advantech-yolo-vision bash
Error: No such container
```

**Root Cause:**  
Container is not running or has different name.

**Solution:**
```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Find your container
docker ps -a | grep advantech

# Start container if stopped
docker start advantech-yolo-vision

# If container name is different
docker exec -it <actual-container-name> bash
```

### Issue 3.3: Container Networking Issues

**Symptoms:**
```bash
Error: Cannot connect to network
Unable to download models
```

**Root Cause:**  
Container network configuration issues.

**Solution:**
```bash
# Check container network
docker network ls

# Inspect container network
docker inspect advantech-yolo-vision | grep -A 10 "Networks"

# Test network from container
docker exec advantech-yolo-vision ping -c 3 8.8.8.8

# If network issues persist, recreate container
docker compose down
docker compose up -d

# Verify network connectivity
docker exec advantech-yolo-vision curl -I https://github.com
```

### Issue 3.4: Container Resource Exhaustion

**Symptoms:**
```bash
OSError: [Errno 28] No space left on device
CUDA out of memory error
```

**Root Cause:**  
Insufficient disk space or GPU memory.

**Solutions:**

**For disk space:**
```bash
# Check disk usage
df -h

# Clean Docker system
docker system prune -a --volumes

# Remove unused images
docker image prune -a

# Check container disk usage
docker exec advantech-yolo-vision df -h
```

**For GPU memory:**
```bash
# Check GPU memory
jtop  # GPU status

# Clear GPU cache (inside container)
docker exec advantech-yolo-vision python3 -c "import torch; torch.cuda.empty_cache()"

# Restart container
docker restart advantech-yolo-vision

# Use smaller models (YOLOv8n instead of YOLOv8s)
```

---

## 4. X11 Display and GUI Issues

### Issue 4.1: Cannot Open Display

**Symptoms:**
```bash
Error: cannot open display: :0
Gtk-WARNING **: cannot open display
```

**Root Cause:**  
X11 authentication or permission issues.

**Complete Solution:**
```bash
# Step 1: Grant X server access
xhost +local:docker

# Step 2: Remove old authentication file
sudo rm -f /tmp/.docker.xauth

# Step 3: Create new authentication file
touch /tmp/.docker.xauth

# Step 4: Set proper ownership
sudo chown $(whoami):$(whoami) /tmp/.docker.xauth

# Step 5: Set proper permissions
chmod 644 /tmp/.docker.xauth

# Step 6: Populate authentication data
xauth nlist $DISPLAY | sed -e 's/^..../ffff/' | xauth -f /tmp/.docker.xauth nmerge -

# Step 7: Verify file contents
xauth -f /tmp/.docker.xauth list

# Step 8: Set environment variable
export XAUTHORITY=/tmp/.docker.xauth

# Step 9: Restart container
docker restart advantech-yolo-vision

# Step 10: Test display
docker exec -e DISPLAY=$DISPLAY -e XAUTHORITY=/tmp/.docker.xauth \
    advantech-yolo-vision xclock
```

### Issue 4.2: X11 Connection Refused

**Symptoms:**
```bash
X11 connection rejected because of wrong authentication
Authorization required, but no authorization protocol specified
```

**Root Cause:**  
MIT-MAGIC-COOKIE authentication failure.

**Solution:**
```bash
# Generate new MIT-MAGIC-COOKIE
xauth generate $DISPLAY . trusted

# Export to Docker auth file
xauth nlist $DISPLAY | sed -e 's/^..../ffff/' | xauth -f /tmp/.docker.xauth nmerge -

# Verify
xauth -f /tmp/.docker.xauth list

# Allow all local connections (for testing only)
xhost +local:

# Restart container
docker restart advantech-yolo-vision
```

### Issue 4.3: Display Works But Window Not Visible

**Symptoms:**
```bash
Application runs without errors but no window appears
```

**Root Cause:**  
Window manager or compositor issues.

**Solution:**
```bash
# Check if X11 forwarding is working
docker exec -e DISPLAY=$DISPLAY advantech-yolo-vision xeyes

# If xeyes doesn't appear, check window manager
wmctrl -m

# Try disabling compositing (if using compositing window manager)
# On host system
xfconf-query -c xfwm4 -p /general/use_compositing -s false

# Test with simple X application
docker exec -e DISPLAY=$DISPLAY advantech-yolo-vision xclock

# Re-enable compositing after testing
xfconf-query -c xfwm4 -p /general/use_compositing -s true
```

### Issue 4.4: OpenCV Display Issues

**Symptoms:**
```bash
OpenCV Error: Can't initialize window
HighGUI error: window creation failed
```

**Root Cause:**  
OpenCV-specific display initialization issues.

**Solution:**
```bash
# Inside container, set Qt platform
docker exec advantech-yolo-vision bash -c "export QT_X11_NO_MITSHM=1"

# Test OpenCV display
docker exec advantech-yolo-vision python3 -c "
import cv2
import numpy as np
img = np.zeros((300, 300, 3), dtype=np.uint8)
cv2.imshow('Test', img)
cv2.waitKey(1000)
cv2.destroyAllWindows()
"

# If still failing, install additional dependencies
docker exec advantech-yolo-vision apt-get update
docker exec advantech-yolo-vision apt-get install -y \
    libgl1-mesa-glx \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender-dev
```

---

## 5. NVIDIA GPU and CUDA Issues

> **⚠️ Important Notice**: NVIDIA GPU drivers, CUDA, and Container Toolkit are third-party software maintained by NVIDIA Corporation. This section provides quick reference commands, but for comprehensive troubleshooting, official support, and the most up-to-date information, please refer to:
> 
> - **[NVIDIA Container Toolkit Documentation](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/index.html)**
> - **[NVIDIA Container Toolkit Installation Guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)**
> - **[NVIDIA JetPack Documentation](https://developer.nvidia.com/embedded/jetpack)**
> - **[NVIDIA Developer Forums](https://forums.developer.nvidia.com/)**
> - **[NVIDIA Container Toolkit GitHub](https://github.com/NVIDIA/nvidia-container-toolkit)**
> - **[NVIDIA Jetson Forums](https://forums.developer.nvidia.com/c/robotics-edge-computing/jetson-embedded-systems/70)**
> 
> Advantech is not responsible for NVIDIA driver installation, GPU configuration, or CUDA compatibility issues. Please contact NVIDIA support for GPU-specific problems.

### Issue 5.1: NVIDIA Runtime Not Found

**Symptoms:**
```bash
Error: could not select device driver "nvidia" with capabilities: [[gpu]]
docker: Error response from daemon: could not select device driver
```

**Root Cause:**  
NVIDIA Container Toolkit not installed or configured.

**Reference**: [NVIDIA Container Toolkit Install Guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)

**Complete Installation:**
```bash
# Step 1: Verify NVIDIA drivers on host
jtop # GPU status

# Step 2: Add NVIDIA repository
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
    sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

# Step 3: Update package list
sudo apt-get update

# Step 4: Install NVIDIA Container Toolkit
sudo apt-get install -y nvidia-container-toolkit

# Step 5: Configure Docker runtime
sudo nvidia-ctk runtime configure --runtime=docker

# Step 6: Restart Docker
sudo systemctl restart docker

# Step 7: Verify installation
docker info | grep -i nvidia
```

**Additional Resources**:
- [NVIDIA Container Toolkit User Guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/user-guide.html)
- [Troubleshooting Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/troubleshooting.html)

### Issue 5.2: GPU Not Visible Inside Container

**Symptoms:**
```bash
$ docker exec advantech-yolo-vision ./wise-bench.sh
CUDA: not found
```

**Root Cause:**  
GPU devices not properly passed to container.

**Reference**: [Docker Runtime Configuration](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/docker-specialized.html)

**Solution:**
```bash
# Check Docker daemon configuration
cat /etc/docker/daemon.json

# Should contain:
{
  "runtimes": {
    "nvidia": {
      "path": "nvidia-container-runtime",
      "runtimeArgs": []
    }
  },
  "default-runtime": "nvidia"
}

# If missing, add it
sudo nano /etc/docker/daemon.json

# Restart Docker
sudo systemctl restart docker

# Recreate container
docker compose down
docker compose up -d

# Verify GPU inside container
docker exec advantech-yolo-vision ./wise-bench.sh
```

**For persistent issues**: Consult [NVIDIA Runtime Configuration](https://github.com/NVIDIA/nvidia-container-toolkit#docker-engine-setup)

### Issue 5.3: CUDA Library Mismatch

**Symptoms:**
```bash
ImportError: libcudart.so.11.0: cannot open shared object file
CUDA version mismatch error
```

**Root Cause:**  
CUDA library versions don't match between host and container.

**Reference**: [NVIDIA CUDA Documentation](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)

**Solution:**
```bash
# Check CUDA version on host
nvcc --version
cat /usr/local/cuda/version.txt

# Check CUDA version in container
docker exec advantech-yolo-vision nvcc --version

# Verify LD_LIBRARY_PATH
docker exec advantech-yolo-vision bash -c 'echo $LD_LIBRARY_PATH'

# Add CUDA libraries to path (in docker-compose.yml)
environment:
  - LD_LIBRARY_PATH=/usr/local/cuda/lib64:/usr/lib/aarch64-linux-gnu:${LD_LIBRARY_PATH}

# Restart container
docker compose down
docker compose up -d
```

**Additional Resources**:
- [CUDA Compatibility Guide](https://docs.nvidia.com/deploy/cuda-compatibility/)
- [JetPack Archive](https://developer.nvidia.com/embedded/jetpack-archive)

### Issue 5.4: CUDA Out of Memory

**Symptoms:**
```bash
RuntimeError: CUDA out of memory. Tried to allocate XX.XX MiB
```

**Root Cause:**  
Model or batch size too large for available GPU memory.

**Reference**: [NVIDIA GPU Memory Management](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#memory-hierarchy)

**Solutions:**
```bash
# Check GPU memory usage
jtop  # GPU status

# Solution 1: Clear GPU cache
docker exec advantech-yolo-vision python3 -c "
import torch
torch.cuda.empty_cache()
print('GPU cache cleared')
"

# Solution 2: Use smaller model
# Instead of YOLOv8s, use YOLOv8n
python3 src/advantech-yolo.py --model yolov8n.pt

# Solution 3: Reduce batch size
# Edit application to use smaller batches

# Solution 4: Enable GPU memory fraction
docker exec advantech-yolo-vision python3 -c "
import torch
torch.cuda.set_per_process_memory_fraction(0.8, 0)
print('GPU memory limited to 80%')
"

# Solution 5: Restart container to reset GPU state
docker restart advantech-yolo-vision
```

**For advanced memory management**: See [PyTorch CUDA Semantics](https://pytorch.org/docs/stable/notes/cuda.html)

**NVIDIA Support Resources**:
- **JetPack Issues**: [NVIDIA Jetson Forums](https://forums.developer.nvidia.com/c/agx-autonomous-machines/jetson-embedded-systems/70/)
- **CUDA Issues**: [NVIDIA CUDA Forums](https://forums.developer.nvidia.com/c/gpu-graphics/cuda/206/)
- **Container Toolkit Issues**: [GitHub Issues](https://github.com/NVIDIA/nvidia-container-toolkit/issues)

---

## 6. GStreamer and Hardware Acceleration Issues

> **⚠️ Important Notice**: GStreamer and NVIDIA multimedia APIs are third-party software. GStreamer is maintained by the GStreamer project, and NVIDIA-specific plugins are part of JetPack SDK. For comprehensive support:
> 
> - **[GStreamer Official Documentation](https://gstreamer.freedesktop.org/documentation/)**
> - **[NVIDIA Multimedia API Documentation](https://docs.nvidia.com/jetson/archives/r35.4.1/DeveloperGuide/text/SD/Multimedia.html)**
> - **[GStreamer Troubleshooting Guide](https://gstreamer.freedesktop.org/documentation/frequently-asked-questions/troubleshooting.html)**
> - **[NVIDIA Jetson Linux Developer Guide](https://docs.nvidia.com/jetson/archives/r35.4.1/DeveloperGuide/index.html)**
> - **[GStreamer Community Support](https://gstreamer.freedesktop.org/lists/)**
> 
> Advantech is not responsible for GStreamer installation, multimedia codec support, or NVIDIA plugin compatibility. Please contact NVIDIA or GStreamer community for platform-specific issues.

### Issue 6.1: GStreamer Warnings on Startup

**Symptoms:**
```bash
WARNING: erroneous pipeline: no element "nvv4l2decoder"
GStreamer: unable to create pipeline
```

**Root Cause:**  
NVIDIA GStreamer plugins not properly loaded or nvargus-daemon not running.

**Reference**: 
- [NVIDIA Accelerated GStreamer Guide](https://docs.nvidia.com/jetson/archives/r35.4.1/DeveloperGuide/text/SD/Multimedia.html#accelerated-gstreamer)
- [GStreamer Plugin System](https://gstreamer.freedesktop.org/documentation/tutorials/basic/dynamic-pipelines.html)

**Solution:**
```bash
# Step 1: Restart nvargus-daemon on host
sudo systemctl restart nvargus-daemon

# Step 2: Verify daemon is running
sudo systemctl status nvargus-daemon

# Step 3: Check GStreamer plugins in container
docker exec advantech-yolo-vision gst-inspect-1.0 nvv4l2decoder

# Step 4: Verify plugin paths
docker exec advantech-yolo-vision bash -c 'echo $GST_PLUGIN_PATH'

# Step 5: List available GStreamer plugins
docker exec advantech-yolo-vision gst-inspect-1.0 | grep nv

# If plugins not found, verify volume mounts in docker-compose.yml
volumes:
  - /usr/lib/aarch64-linux-gnu/gstreamer-1.0:/usr/lib/aarch64-linux-gnu/gstreamer-1.0:ro
```

### Issue 6.2: Hardware Video Decoding Not Working

**Symptoms:**
```bash
Video playback using software decoder instead of hardware
Low FPS during video processing
```

**Root Cause:**  
Hardware decoder devices not accessible or not configured.

**Reference**: 
- [NVIDIA Video Decode/Encode](https://docs.nvidia.com/jetson/archives/r35.4.1/DeveloperGuide/text/SD/Multimedia.html#video-encode-and-decode)
- [V4L2 Video Decoder](https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/v4l2.html)

**Solution:**
```bash
# Check available video devices
ls -la /dev/nvhost-*
ls -la /dev/video*

# Verify devices are mounted in container
docker exec advantech-yolo-vision ls -la /dev/nvhost-*

# Test hardware decoder
docker exec advantech-yolo-vision gst-launch-1.0 \
    filesrc location=/advantech/data/test.mp4 ! \
    qtdemux ! h264parse ! \
    nvv4l2decoder ! \
    nvvidconv ! \
    'video/x-raw,format=NV12' ! \
    fakesink

# If devices not accessible, ensure docker-compose.yml has:
devices:
  - /dev/nvhost-ctrl
  - /dev/nvhost-ctrl-gpu
  - /dev/nvhost-gpu
  - /dev/nvhost-as-gpu
  - /dev/nvhost-vic
  - /dev/nvhost-msenc
  - /dev/nvhost-nvdec
  - /dev/nvhost-nvjpg
```

### Issue 6.3: GStreamer Pipeline Creation Fails

**Symptoms:**
```bash
ERROR: pipeline could not be constructed: no element "nvv4l2h264enc"
```

**Root Cause:**  
Missing or incompatible GStreamer plugins.

**Solution:**
```bash
# Install GStreamer packages on host
sudo apt-get install -y \
    gstreamer1.0-tools \
    gstreamer1.0-plugins-good \
    gstreamer1.0-plugins-bad \
    gstreamer1.0-plugins-ugly \
    gstreamer1.0-libav \
    gstreamer1.0-plugins-base

# Verify plugin installation
gst-inspect-1.0 nvv4l2h264enc
gst-inspect-1.0 nvv4l2decoder

# Test complete pipeline
gst-launch-1.0 -v \
    videotestsrc num-buffers=100 ! \
    'video/x-raw,width=1280,height=720,framerate=30/1' ! \
    nvvidconv ! \
    'video/x-raw(memory:NVMM),format=NV12' ! \
    nvv4l2h264enc ! \
    h264parse ! \
    qtmux ! \
    filesink location=test.mp4
```

### Issue 6.4: Video Encoding Performance Issues

**Symptoms:**
```bash
Video encoding is slow
High CPU usage during encoding
```

**Root Cause:**  
Not using hardware encoder or encoder settings not optimized.

**Solution:**
```bash
# Verify hardware encoder is being used
docker exec advantech-yolo-vision python3 -c "
import subprocess
result = subprocess.run(['gst-inspect-1.0', 'nvv4l2h264enc'], 
                       capture_output=True, text=True)
print(result.stdout)
"

# Test hardware encoder performance
time gst-launch-1.0 \
    videotestsrc num-buffers=300 ! \
    'video/x-raw,width=1920,height=1080,framerate=30/1' ! \
    nvvidconv ! \
    'video/x-raw(memory:NVMM),format=NV12' ! \
    nvv4l2h264enc bitrate=8000000 ! \
    h264parse ! \
    qtmux ! \
    filesink location=test_hw.mp4

# Compare with software encoder
time gst-launch-1.0 \
    videotestsrc num-buffers=300 ! \
    'video/x-raw,width=1920,height=1080,framerate=30/1' ! \
    x264enc bitrate=8000 ! \
    h264parse ! \
    qtmux ! \
    filesink location=test_sw.mp4
```

---

## 7. Model Download and Import Issues

### Issue 7.1: Model Download Fails

**Symptoms:**
```bash
ConnectionError: Failed to download model
URLError: unable to resolve host
```

**Root Cause:**  
Network connectivity issues or firewall blocking downloads.

**Solution:**
```bash
# Test internet connectivity from container
docker exec advantech-yolo-vision ping -c 3 github.com
docker exec advantech-yolo-vision curl -I https://github.com

# Test model download URL
docker exec advantech-yolo-vision curl -I \
    https://github.com/ultralytics/assets/releases/download/v0.0.0/yolov8n.pt

# If connection fails, check host networking
ping -c 3 github.com

# Configure DNS in docker-compose.yml if needed
dns:
  - 8.8.8.8
  - 8.8.4.4

# Manually download model on host and copy to container
wget https://github.com/ultralytics/assets/releases/download/v0.0.0/yolov8n.pt
docker cp yolov8n.pt advantech-yolo-vision:/advantech/models/
```

### Issue 7.2: Model Import Errors

**Symptoms:**
```bash
RuntimeError: Failed to load model
AttributeError: module 'ultralytics' has no attribute 'YOLO'
```

**Root Cause:**  
Ultralytics installation issues or version mismatch.

**Solution:**
```bash
# Check Ultralytics version
docker exec advantech-yolo-vision python3 -c "import ultralytics; print(ultralytics.__version__)"

# Reinstall Ultralytics with correct version
docker exec advantech-yolo-vision pip install ultralytics==8.0.43 --no-deps --force-reinstall
docker exec advantech-yolo-vision pip install ultralytics-thop==2.0.14 --no-deps --force-reinstall

# Verify installation
docker exec advantech-yolo-vision python3 -c "from ultralytics import YOLO; print('OK')"

# Test model loading
docker exec advantech-yolo-vision python3 -c "
from ultralytics import YOLO
model = YOLO('yolov8n.pt')
print('Model loaded successfully')
"
```

### Issue 7.3: Model Compatibility Issues

**Symptoms:**
```bash
RuntimeError: Model was trained with a different version of Ultralytics
KeyError: 'model.names' not found
```

**Root Cause:**  
Model format incompatibility with current Ultralytics version.

**Solution:**
```bash
# Re-download the model
docker exec advantech-yolo-vision rm -f yolov8n.pt
docker exec advantech-yolo-vision python3 src/advantech-coe-model-load.py --task detection --size n

# Or export and re-import the model
docker exec advantech-yolo-vision python3 -c "
from ultralytics import YOLO
model = YOLO('yolov8n.pt')
model.export(format='onnx')
"

# Use the exported ONNX model
docker exec advantech-yolo-vision python3 src/advantech-yolo.py \
    --model yolov8n.onnx --input data/test.mp4
```

### Issue 7.4: Custom Model Loading Issues

**Symptoms:**
```bash
FileNotFoundError: Model file not found
RuntimeError: Invalid model architecture
```

**Root Cause:**  
Custom model path or format issues.

**Solution:**
```bash
# Verify model file exists
docker exec advantech-yolo-vision ls -la /advantech/models/

# Check model file format
docker exec advantech-yolo-vision file /advantech/models/custom_model.pt

# Test with absolute path
docker exec advantech-yolo-vision python3 src/advantech-yolo.py \
    --model /advantech/models/custom_model.pt \
    --input /advantech/data/test.mp4

# Validate model structure
docker exec advantech-yolo-vision python3 -c "
import torch
model = torch.load('/advantech/models/custom_model.pt')
print('Model keys:', model.keys())
"
```

---

## 8. Performance and Memory Issues

### Issue 8.1: Low Inference FPS

**Symptoms:**
```bash
Inference running at <10 FPS
Expected 30-60 FPS but getting 5-15 FPS
```

**Root Cause:**  
Not using GPU acceleration or suboptimal configuration.

**Solutions:**
```bash
# Solution 1: Verify GPU is being used
docker exec advantech-yolo-vision python3 -c "
import torch
print('CUDA available:', torch.cuda.is_available())
print('CUDA device:', torch.cuda.get_device_name(0))
"

# Solution 2: Use TensorRT optimization
docker exec advantech-yolo-vision python3 src/advantech-coe-model-export.py \
    --task detection --size n --format engine --half

# Solution 3: Use smaller input resolution
python3 src/advantech-yolo.py \
    --model yolov8n.pt \
    --input data/test.mp4 \
    --imgsz 416  # Instead of default 640

# Solution 4: Enable half precision
python3 src/advantech-yolo.py \
    --model yolov8n.pt \
    --input data/test.mp4 \
    --half

# Solution 5: Use batch processing
# Edit advantech-yolo.py to increase batch size
```

### Issue 8.2: Memory Leaks During Long Processing

**Symptoms:**
```bash
Memory usage continuously increases
System becomes unresponsive after processing multiple videos
```

**Root Cause:**  
Memory not being properly released between processing cycles.

**Solution:**
```bash
# Monitor memory usage
docker stats advantech-yolo-vision

# Inside container, add memory cleanup
docker exec advantech-yolo-vision python3 -c "
import gc
import torch

# Clear GPU cache
torch.cuda.empty_cache()

# Force garbage collection
gc.collect()

print('Memory cleaned')
"

# Restart container periodically
docker restart advantech-yolo-vision

# Increase shared memory size in docker-compose.yml
shm_size: '4gb'  # Increase from 2gb
```

### Issue 8.3: CPU Bottleneck

**Symptoms:**
```bash
CPU usage at 100% but GPU usage low
Slow preprocessing/postprocessing
```

**Root Cause:**  
CPU-bound operations not optimized.

**Solution:**
```bash
# Check resource usage
docker exec advantech-yolo-vision top

# Optimize preprocessing with GStreamer
# Use hardware-accelerated video decoding

# Reduce preprocessing overhead
# Use native resolution when possible

# Enable multi-threading
export OMP_NUM_THREADS=6
export MKL_NUM_THREADS=6

# Restart container with optimizations
docker restart advantech-yolo-vision
```

### Issue 8.4: Disk I/O Bottleneck

**Symptoms:**
```bash
Slow video reading/writing
High I/O wait times
```

**Root Cause:**  
Slow storage or inefficient I/O patterns.

**Solution:**
```bash
# Check disk I/O
iostat -x 1

# Use faster storage location
# Mount SSD/NVMe for results directory

# Enable write caching
# Add to docker-compose.yml:
volumes:
  - ./results:/advantech/results:rw,cached

# Reduce output quality if needed
# Lower bitrate for output videos

# Process in RAM if possible
tmpfs:
  - /tmp:size=2G
```
### Issue 8.5: Memory Exhaustion
**Symptoms:**
```bash
System freezes or becomes unresponsive during inference with Out of memory errors 
```

**Root Cause:**  
Insufficient swap space configured for handling memory spikes during intensive processing.
**Solution:**
```bash

# Check current swap status
free -h
swapon --show

# Create 64GB swap file
sudo swapoff -a  # Disable existing swap
sudo fallocate -l 64G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Verify swap is active
swapon --show
free -h

# Make swap permanent across reboots
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Optimize swap behavior for better performance
sudo sysctl vm.swappiness=10
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf

# Restart Docker to apply changes
sudo systemctl restart docker
```
### Issue 8.6: Ollama Model Unloaded After Idle Period

**Symptoms:**
```bash
Model reloading on every request after idle time
```

**Root Cause:**  
Ollama unloads models after idle timeout (default: 5 minutes).

**Reference**: [Ollama FAQ](https://docs.ollama.com/faq#how-do-i-keep-a-model-loaded-in-memory-or-make-it-unload-immediately)

**Solutions:**
```bash
# Keep model loaded indefinitely
curl http://localhost:11434/api/generate -d '{"model": "llama3", "keep_alive": -1}'

# Or set timeout (e.g., 1 hour)
curl http://localhost:11434/api/generate -d '{"model": "llama3", "keep_alive": "1h"}'

# Or set via environment variable
export OLLAMA_KEEP_ALIVE=-1

# For Docker, add to docker-compose.yml:
environment:
  - OLLAMA_KEEP_ALIVE=-1
```

**Verification:**
```bash
# Check loaded models
ollama ps
```
---

## 9. Network and Connectivity Issues

### Issue 9.1: Container Cannot Access Internet

**Symptoms:**
```bash
Unable to download models
Cannot access external APIs
Connection timeouts
```

**Root Cause:**  
Network configuration or firewall issues.

**Solution:**
```bash
# Test connectivity from host
ping -c 3 8.8.8.8
ping -c 3 github.com

# Test from container
docker exec advantech-yolo-vision ping -c 3 8.8.8.8
docker exec advantech-yolo-vision curl -I https://github.com

# Check Docker network
docker network ls
docker network inspect bridge

# Add custom DNS to docker-compose.yml
dns:
  - 8.8.8.8
  - 8.8.4.4
  - 1.1.1.1

# Restart container
docker compose down
docker compose up -d
```

### Issue 9.2: Slow Download Speeds

**Symptoms:**
```bash
Model downloads taking very long time
Timeouts during large file downloads
```

**Root Cause:**  
Network bandwidth limitations or DNS issues.

**Solution:**
```bash
# Test download speed
docker exec advantech-yolo-vision wget --output-document=/dev/null \
    http://speedtest.tele2.net/100MB.zip

# Use alternative model sources
# Download models on host with better connection
wget https://github.com/ultralytics/assets/releases/download/v0.0.0/yolov8n.pt
docker cp yolov8n.pt advantech-yolo-vision:/advantech/models/

# Configure download timeout
docker exec advantech-yolo-vision pip config set global.timeout 300
```

### Issue 9.3: Port Conflicts

**Symptoms:**
```bash
Error: port is already allocated
Cannot bind to port
```

**Root Cause:**  
Port already in use by another service.

**Solution:**
```bash
# Check what's using the port
sudo lsof -i :PORT_NUMBER
sudo netstat -tulpn | grep PORT_NUMBER

# Stop conflicting service
sudo systemctl stop SERVICE_NAME

# Or change port in docker-compose.yml
ports:
  - "8080:8080"  # Change to available port

# Restart container
docker compose down
docker compose up -d
```

---

## 10. Permission and Access Issues

### Issue 10.1: Permission Denied Errors

**Symptoms:**
```bash
docker: permission denied while trying to connect to the Docker daemon socket
```

**Root Cause:**  
User not in docker group.

**Solution:**
```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Log out and log back in, or use:
newgrp docker

# Verify group membership
groups | grep docker

# Test Docker without sudo
docker ps
```

### Issue 10.2: File Access Issues Inside Container

**Symptoms:**
```bash
PermissionError: [Errno 13] Permission denied
Cannot write to mounted volume
```

**Root Cause:**  
File ownership or permission mismatch.

**Solution:**
```bash
# Check file permissions on host
ls -la models/ data/ results/

# Fix permissions on host
sudo chown -R $USER:$USER models/ data/ results/
chmod -R 755 models/ data/ results/

# If still having issues, run container as root
# Add to docker-compose.yml:
user: "0:0"

# Or fix permissions inside container
docker exec -u root advantech-yolo-vision chown -R 1000:1000 /advantech
```

### Issue 10.3: Device Access Denied

**Symptoms:**
```bash
Permission denied accessing /dev/video0
Cannot open camera device
```

**Root Cause:**  
User not in video group or device permissions.

**Solution:**
```bash
# Add user to video group on host
sudo usermod -aG video $USER

# Check device permissions
ls -la /dev/video*
ls -la /dev/nvhost-*

# Fix device permissions if needed
sudo chmod 666 /dev/video*

# Ensure devices are mounted in docker-compose.yml
devices:
  - /dev/video0:/dev/video0

# Restart container
docker restart advantech-yolo-vision
```

---

## Additional Debugging Tools

### System Information Collection

```bash
#!/bin/bash
# Save as collect_debug_info.sh

echo "=== System Information ===" > debug_info.txt
uname -a >> debug_info.txt
cat /etc/os-release >> debug_info.txt

echo -e "\n=== JetPack Version ===" >> debug_info.txt
cat /etc/nv_tegra_release >> debug_info.txt

echo -e "\n=== Docker Version ===" >> debug_info.txt
docker --version >> debug_info.txt
docker compose version >> debug_info.txt

echo -e "\n=== NVIDIA Driver ===" >> debug_info.txt
jtop  # GPU status  >> debug_info.txt

echo -e "\n=== CUDA Version ===" >> debug_info.txt
nvcc --version >> debug_info.txt

echo -e "\n=== Container Status ===" >> debug_info.txt
docker ps -a >> debug_info.txt

echo -e "\n=== Container Logs ===" >> debug_info.txt
docker logs advantech-yolo-vision >> debug_info.txt 2>&1

echo -e "\n=== System Resources ===" >> debug_info.txt
free -h >> debug_info.txt
df -h >> debug_info.txt

echo -e "\n=== Network Status ===" >> debug_info.txt
ip addr show >> debug_info.txt

echo "Debug information saved to debug_info.txt"
```

### Container Health Check

```bash
#!/bin/bash
# Save as check_container_health.sh

echo "Checking container health..."

# Check if container is running
if docker ps | grep -q advantech-yolo-vision; then
    echo "✓ Container is running"
else
    echo "✗ Container is not running"
    exit 1
fi

# Check GPU access
if docker exec advantech-yolo-vision jtop >/dev/null 2>&1; then
    echo "✓ GPU access working"
else
    echo "✗ GPU access failed"
fi

# Check Python environment
if docker exec advantech-yolo-vision python3 -c "from ultralytics import YOLO" 2>/dev/null; then
    echo "✓ Python environment OK"
else
    echo "✗ Python environment has issues"
fi

# Check X11 display
if docker exec -e DISPLAY=$DISPLAY advantech-yolo-vision xdpyinfo >/dev/null 2>&1; then
    echo "✓ X11 display working"
else
    echo "✗ X11 display not working"
fi

# Check GStreamer
if docker exec advantech-yolo-vision gst-inspect-1.0 nvv4l2decoder >/dev/null 2>&1; then
    echo "✓ GStreamer hardware acceleration available"
else
    echo "✗ GStreamer hardware acceleration not available"
fi

echo "Health check complete"
```

---

---

## Third-Party Software Support Matrix

This container integrates multiple third-party software components. For issues specific to these components, please consult their official support channels:

| Component | Maintainer | Official Support |
|-----------|-----------|------------------|
| **Docker Engine** | Docker, Inc. | [Docker Docs](https://docs.docker.com/) • [Forums](https://forums.docker.com/) • [GitHub](https://github.com/docker/docker-ce/issues) |
| **Docker Compose** | Docker, Inc. | [Compose Docs](https://docs.docker.com/compose/) • [GitHub](https://github.com/docker/compose/issues) |
| **NVIDIA Container Toolkit** | NVIDIA Corp. | [Toolkit Docs](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/) • [GitHub](https://github.com/NVIDIA/nvidia-container-toolkit) |
| **CUDA** | NVIDIA Corp. | [CUDA Docs](https://docs.nvidia.com/cuda/) • [Forums](https://forums.developer.nvidia.com/c/gpu-graphics/cuda/206/) |
| **JetPack SDK** | NVIDIA Corp. | [JetPack Docs](https://developer.nvidia.com/embedded/jetpack) • [Forums](https://forums.developer.nvidia.com/c/agx-autonomous-machines/jetson-embedded-systems/70/) |
| **GStreamer** | GStreamer Project | [GStreamer Docs](https://gstreamer.freedesktop.org/documentation/) • [Mailing Lists](https://gstreamer.freedesktop.org/lists/) |
| **PyTorch** | Meta/PyTorch Foundation | [PyTorch Docs](https://pytorch.org/docs/) • [Forums](https://discuss.pytorch.org/) |
| **Ultralytics YOLO** | Ultralytics | [Ultralytics Docs](https://docs.ultralytics.com/) • [GitHub](https://github.com/ultralytics/ultralytics/issues) |
| **OpenCV** | OpenCV Team | [OpenCV Docs](https://docs.opencv.org/) • [Forum](https://forum.opencv.org/) |

## Advantech-Specific Support

**For issues related to this container specifically (not the underlying third-party software)**:

**What we support:**
- Container configuration and deployment
- Application-level issues with our YOLO utilities
- Documentation and usage questions
- Hardware compatibility with Advantech devices

**What we don't support:**
- Docker/Docker Compose installation and configuration issues
- NVIDIA driver, CUDA, or GPU issues
- JetPack installation or upgrade issues
- GStreamer plugin or pipeline issues
- Operating system or kernel issues
- Third-party library compatibility issues
- Integration issues between components

**Contact Channels:**
- **GitHub Issues**: [Report Container Issues](https://github.com/Advantech-EdgeSync-Containers/Advantech-YOLO-Vision-Applications/issues)
- **Documentation**: [Project Wiki](https://github.com/Advantech-EdgeSync-Containers/Advantech-YOLO-Vision-Applications)

**Before Contacting Support:**

1. **Verify the issue is container-specific** (not Docker/NVIDIA/GStreamer)
2. **Collect debug information**:
   ```bash
   ./collect_debug_info.sh
   ./check_container_health.sh
   ```
3. **Check existing issues**: Search [GitHub Issues](https://github.com/Advantech-EdgeSync-Containers/Advantech-YOLO-Vision-Applications/issues)
4. **Review documentation**: Ensure you've followed all prerequisite steps
5. **Test on supported hardware**: Jetson Orin NX 8GB with JetPack 5.1.1+

## Getting Additional Help

If you've tried the solutions above and still have issues:

1. **Collect Debug Information:**
   ```bash
   ./collect_debug_info.sh
   ```

2. **Check Container Logs:**
   ```bash
   docker logs advantech-yolo-vision > container.log
   ```

3. **Run Health Check:**
   ```bash
   ./check_container_health.sh
   ```

4. **Contact Support:**
   - **GitHub Issues**: [Report Issue](https://github.com/Advantech-EdgeSync-Containers/Advantech-YOLO-Vision-Applications/issues)
   - Include: debug_info.txt, container.log, health check output

---

## Preventive Maintenance

### Regular Maintenance Tasks

```bash
# Weekly: Clean Docker system
docker system prune -a --volumes

# Weekly: Clear GPU cache
docker exec advantech-yolo-vision python3 -c "import torch; torch.cuda.empty_cache()"

# Monthly: Update container image
docker compose pull
docker compose down
docker compose up -d

# Monthly: Restart NVIDIA services
sudo systemctl restart nvargus-daemon
sudo systemctl restart docker
```

### Backup and Recovery

```bash
# Backup models and results
tar -czf backup_$(date +%Y%m%d).tar.gz models/ results/

# Save container configuration
docker commit advantech-yolo-vision advantech-yolo-vision:backup

# Export container
docker save advantech-yolo-vision:backup > container_backup.tar
```

---

**Document Version:** 2.0  
**Last Updated:** Nov 2025  
**Maintained by:** Advantech Center of Excellence

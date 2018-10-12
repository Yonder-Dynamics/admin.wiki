Current Yonder Software projects. This list is subject to change and will evolve as items are added, modified, and completed.

# Interface
* Grafana onboarding and setup
  * Custom grafana plugins for driving, video feed, etc
* Prometheus onboarding and setup
  * Collect metrics about onboard processors
* Build out HTTP bridge module for frontend
  * Remove joystick calculations into separate module
* Low Latency video streaming
  * MJPEG stream: encode input frames and serve them from the HTTP bridge

# Autonomy
* [__CRITICAL__] Plan autonomy design
* Octomap and pointcloud module

# Microcontrollers
* Build `avrdude` toolchain to bypass Arduino IDE
* Arduino code overhaul
  * PID loops and wheel control smoothing
  * Software limit switches for safety
  * Serial communication protocol
* Arduino driver overhaul
  * Rewrite critical paths in `Go` for concurrency and speed
* Finish BeagleBone configuration
  * Device tree setup to use integrated microcontrollers
  * PRU microcontroller onboarding
* Design and test sensor suite

# Systems
* Tune Redis instance for our hardware and use case
  * Read the warning messages, do research, mess with the config file
* Set up a slave Redis instance
* Kubernetes onboarding and setup
  * Use Kubernetes as our "boot manager" to start containerized services
* Additional processor as master kubernetes node and storage driver
* Ground control cluster as spillover
* NVIDIA Xavier setup and configuration

# Network
* Learn more about antenna (Rocket M5)
  * Configure antenna as WiFi gateway
  * Get signal strength
* Investigate protocol layer optimizations
* Benchmark antenna bandwidth and our bandwidth needs
* Automatic antenna orientation
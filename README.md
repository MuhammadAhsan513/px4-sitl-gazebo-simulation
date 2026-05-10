# PX4 SITL Gazebo Simulation with QGroundControl

This guide provides step-by-step instructions to set up a **Software in the Loop (SITL)** simulation environment on **Ubuntu 20.04 LTS** or **Ubuntu 22.04**, utilizing **PX4-Autopilot**, **Gazebo 11**, and **QGroundControl**.

> **What is SITL?**
> Software in the Loop (SITL) is a simulation technique that lets you run flight controller software (PX4) on your computer without real hardware. The drone exists virtually — you can test flight modes, missions, and behaviours safely before flying a real drone.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [PX4 Installation](#px4-installation)
3. [Java Verification/Installation](#java-verificationinstallation)
4. [Gazebo Installation](#gazebo-installation)
5. [QGroundControl Installation](#qgroundcontrol-installation)
6. [Running the Simulation](#running-the-simulation)

---

## Prerequisites

Before starting, make sure you have the following:

- A machine running **Ubuntu 20.04 LTS** or **Ubuntu 22.04**
- A working **internet connection** for downloading necessary software packages
- Basic familiarity with using the **Linux terminal**

> **Why Ubuntu?** PX4, Gazebo, and QGroundControl are all primarily developed and tested on Ubuntu Linux. While other platforms may work, Ubuntu gives the most reliable and documented experience.

---

## PX4 Installation

PX4 is the open-source flight control software that will run our simulated drone.

### Step 1 — Open a terminal

Open a terminal on your system by pressing `Ctrl + Alt + T` or searching for "Terminal" in your applications menu.

---

### Step 2 — Navigate to your home directory

```bash
cd ~
```

> **What this does:** `cd` stands for "change directory". The `~` symbol is a shortcut that always refers to your home directory (e.g., `/home/yourname`). This ensures that PX4 is cloned in a predictable, easy-to-find location.

---

### Step 3 — Clone the PX4-Autopilot repository

```bash
git clone https://github.com/PX4/PX4-Autopilot.git --recursive
```

> **What this does:**
> - `git clone` downloads a copy of the PX4 source code from GitHub to your computer.
> - The URL points to the official PX4-Autopilot repository.
> - `--recursive` is critical — PX4 uses **submodules** (other repositories nested inside it). Without this flag, those submodules won't be downloaded and the build will fail.
>
> **This may take several minutes** depending on your internet speed, as the repository is large.

---

### Step 4 — Navigate to the setup directory

```bash
cd PX4-Autopilot/Tools/setup
```

> **What this does:** Moves you into the folder that contains the setup scripts. `PX4-Autopilot/Tools/setup` is where PX4 stores the automated installation scripts for different operating systems.

---

### Step 5 — Run the setup script for Ubuntu

```bash
bash ubuntu.sh
```

> **What this does:** This runs PX4's official Ubuntu setup script. It automatically installs all the tools and dependencies PX4 needs to build and run, including:
> - Build tools (cmake, gcc, ninja)
> - Python dependencies
> - Simulation dependencies
> - Gazebo (on Ubuntu 22.04)
>
> **This will take a while** (potentially 10–30 minutes). You may be prompted to enter your password. Let it finish completely before moving on.

---

### Step 6 — Install Gazebo manually (Ubuntu 20.04 only)

> **Skip this step if you are on Ubuntu 22.04** — Gazebo is already installed by the script above.

If you are on **Ubuntu 20.04**, run the following commands one by one:

```bash
sudo wget https://packages.osrfoundation.org/gazebo.gpg -O /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
```

> Downloads and saves the official Gazebo GPG signing key. This key is used by your system to verify that Gazebo packages are authentic and haven't been tampered with.

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
```

> Adds the official Gazebo package repository to your system's list of software sources. `$(dpkg --print-architecture)` automatically detects your system architecture (e.g., amd64), and `$(lsb_release -cs)` automatically detects your Ubuntu version codename (e.g., focal).

```bash
sudo apt-get update
```

> Refreshes the list of available packages from all repositories, including the Gazebo one you just added.

```bash
sudo apt-get install gz-garden
```

> Installs Gazebo from the repository you just added.

---

### Step 7 — Update and upgrade your system

```bash
sudo apt update && sudo apt upgrade -y
```

> **What this does:**
> - `sudo apt update` — refreshes the package list so your system knows about the latest versions of all software.
> - `sudo apt upgrade -y` — upgrades all installed packages to their latest versions. The `-y` flag automatically answers "yes" to any confirmation prompts so you don't have to manually approve each one.
>
> This ensures your system is fully up to date before continuing.

---

## Java Verification/Installation

Some PX4 build tools require Java. This section ensures you have a compatible version installed.

### Step 1 — Check if Java is already installed

```bash
java -version
```

> **What this does:** Asks the system which version of Java is currently installed.
>
> **If Java is installed**, you will see output similar to:
> ```
> openjdk version "18.0.2" 2022-07-19
> ```
> If you see this, **skip to the PX4 Installation section**.
>
> **If Java is NOT installed**, you will see:
> ```
> Command 'java' not found
> ```
> In that case, continue with Step 2 below.

---

### Step 2 — Install OpenJDK 18 (only if Java is not found)

Install both the JDK (development kit) and JRE (runtime environment):

```bash
sudo apt-get install openjdk-18-jdk
```

> **JDK (Java Development Kit):** Contains tools for compiling and building Java programs. Required for building PX4 tools.

```bash
sudo apt-get install openjdk-18-jre
```

> **JRE (Java Runtime Environment):** Contains everything needed to *run* Java programs. Required for executing Java-based tools.

Now verify the installation was successful:

```bash
java -version
```

> You should now see output similar to `openjdk version "18..."`. If you do, Java is correctly installed.

---

### Step 3 — Modify the ubuntu.sh script (only if you encounter a Java version error later)

> **You do not need to do this now.** Only come back to this step if you get an error message later that says something like "wrong Java version" or "Java 14 required".

If you do encounter such an error, open the setup script:

```bash
nano PX4-Autopilot/Tools/setup/ubuntu.sh
```

> `nano` is a simple text editor inside the terminal. This opens the `ubuntu.sh` script for editing.

Make the following changes inside the editor:

- Find the line containing `java_version=` and change the number to `18` (or whichever version you have installed)
- Replace `libgazebo$gazeboversion-dev` with `libgazebo-dev`
- Replace `gazebo$gazeboversion` with `gazebo`

Save and exit:
- Press `Ctrl + O` to write/save the changes
- Press `Enter` to confirm the filename
- Press `Ctrl + X` to exit the editor

---

## Gazebo Installation

Gazebo is the 3D simulation environment where your virtual drone will fly.

### Step 1 — Navigate to your home directory

```bash
cd ~
```

> Returns you to your home directory to keep things organised before installing Gazebo.

---

### Step 2 — Install Gazebo

```bash
curl -sSL http://get.gazebosim.org | sh
```

> **What this does:**
> - `curl` is a tool for downloading content from the internet.
> - `-sSL` flags mean: silent mode (`-s`), show errors if they occur (`-S`), and follow redirects (`-L`).
> - This downloads and immediately runs the official Gazebo installer script.
> - The `| sh` part pipes the downloaded script directly into the shell to execute it.
>
> **This may take several minutes** as it downloads and installs Gazebo.

---

### Step 3 — Add your user to the dialout group

```bash
sudo usermod -a -G dialout $USER
```

> **What this does:**
> - `usermod` is a command to modify user account settings.
> - `-a` means "append" (add to, don't replace existing groups).
> - `-G dialout` adds you to the `dialout` group.
> - `$USER` automatically uses your current username.
>
> **Why is this needed?** The `dialout` group controls access to serial ports (like `/dev/ttyUSB0`). QGroundControl needs serial port access to communicate with flight controllers and simulation interfaces. Without being in this group, you would get "Permission denied" errors when connecting to devices.
>
> **Important:** This change does not take effect until you log out and log back in (see Step 6).

---

### Step 4 — Remove ModemManager

```bash
sudo apt-get remove modemmanager -y
```

> **What this does:** Uninstalls the `ModemManager` service from your system.
>
> **Why?** ModemManager is a system service that automatically manages mobile broadband connections. The problem is that it aggressively scans all serial ports looking for modems — and it often mistakes flight controller serial connections for modems. This can interfere with QGroundControl's ability to communicate with PX4. Removing it prevents these conflicts entirely.
>
> The `-y` flag automatically confirms the removal without asking you.

---

### Step 5 — Install GStreamer plugins

```bash
sudo apt install gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-gl -y
```

> **What this does:** Installs three GStreamer multimedia framework plugins:
>
> - `gstreamer1.0-plugins-bad` — A collection of additional GStreamer plugins that provide support for various video formats and streaming protocols. Called "bad" not because they are dangerous, but because they don't meet the project's quality/documentation standards yet.
> - `gstreamer1.0-libav` — Integrates the FFmpeg/libav library into GStreamer, enabling support for a wide range of video and audio codecs.
> - `gstreamer1.0-gl` — Provides OpenGL-based video rendering support, which QGroundControl uses for its video display features.
>
> **Why are these needed?** QGroundControl uses GStreamer to display live video feeds from the drone's camera during simulation (and real flights). Without these plugins, the video stream feature will not work.

---

### Step 6 — Log out and log back in

> **This step is required and must not be skipped.**

After adding yourself to the `dialout` group in Step 3, Linux does not apply group membership changes to your current session — it only applies them when you start a **new login session**.

**How to log out:**
1. Click your username or the system menu in the **top-right corner** of your Ubuntu desktop
2. Click **"Log Out"**
3. Wait for the login screen to appear
4. Enter your password and log back in

**To verify the group change was applied**, open a terminal after logging back in and run:

```bash
groups
```

You should see `dialout` listed in the output. If it appears, the group change was successfully applied and you can continue.

> **Alternative (terminal only, no full logout needed):**
> If you only want to apply the change in your current terminal session without logging out completely, run:
> ```bash
> newgrp dialout
> ```
> Note: this only affects the current terminal window, not the whole system session.

---

## QGroundControl Installation

QGroundControl (QGC) is the ground control station software — it provides a map interface, telemetry display, and flight controls to communicate with your simulated (or real) drone.

### Step 1 — Download QGroundControl

Download the QGroundControl AppImage from the official website:

> [Download QGroundControl](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/getting_started/download_and_install.html)

Save the file to your **Downloads** folder. The downloaded file will be named something like `QGroundControl-x86_64.AppImage`.

> **What is an AppImage?** An AppImage is a portable application format for Linux. It contains everything the application needs to run, bundled into a single file. You don't need to "install" it — you just make it executable and run it directly.

---

### Step 2 — Navigate to the Downloads directory

```bash
cd ~/Downloads
```

> **What this does:** Changes your current terminal location to the Downloads folder where the QGroundControl file was saved. `~/Downloads` is shorthand for `/home/yourname/Downloads`.

---

### Step 3 — Verify the downloaded filename

Before running the next command, confirm the exact filename by listing the contents of the Downloads folder:

```bash
ls ~/Downloads
```

> **What this does:** Lists all files in your Downloads directory. Look for the QGroundControl file. The filename may differ slightly from what the README originally said.
>
> For example, the file will likely be named:
> ```
> QGroundControl-x86_64.AppImage
> ```
> Note the `-x86_64` part — this indicates the file is built for 64-bit x86 processors (which is standard for most modern computers).

---

### Step 4 — Make the AppImage executable

```bash
chmod +x ./QGroundControl-x86_64.AppImage
```

> **What this does:**
> - `chmod` stands for "change mode" — it changes the permissions of a file.
> - `+x` adds the "executable" permission, which tells Linux that this file is allowed to be run as a program.
> - `./` means "in the current directory".
>
> **Why is this needed?** When you download a file from the internet, Linux marks it as non-executable for security reasons. You must explicitly grant execute permission before you can run it.
>
> **If you get an error like** `cannot access './QGroundControl-x86_64.AppImage': No such file or directory`, it means either:
> - The file was saved with a different name — use `ls ~/Downloads` to check the exact name
> - The file is in a different folder — use `find ~/ -name "*.AppImage"` to locate it

---

### Step 5 — Run QGroundControl

```bash
./QGroundControl-x86_64.AppImage
```

> **What this does:** Launches QGroundControl. The `./` prefix tells the terminal to run the file from the current directory.
>
> When QGroundControl starts, you will see some debug messages in the terminal like:
> ```
> Settings location "/home/yourname/.config/QGroundControl/QGroundControl.ini" Is writable?: true
> Filter rules "..."
> ```
> **These are completely normal** — they are just informational log messages, not errors.
>
> **Important:** Do **not** close the terminal or press `Ctrl + C` while QGroundControl is running. Pressing `Ctrl + C` in the terminal will immediately close QGroundControl.

---

## Running the Simulation

You will need **two separate terminal windows** open at the same time — one for the PX4 simulation and one for QGroundControl. Both must run simultaneously.

---

### Terminal 1 — Start the PX4 SITL Gazebo Simulation

#### Step 1 — Navigate to the PX4-Autopilot directory

```bash
cd ~/PX4-Autopilot
```

> **What this does:** Moves you into the PX4-Autopilot folder where the build system is located.

---

#### Step 2 — Build and run the simulation

```bash
make px4_sitl gazebo
```

> **What this does:**
> - `make` is a build tool that compiles and runs software based on instructions in a Makefile.
> - `px4_sitl` tells make to build PX4 in Software In The Loop (simulation) mode, instead of building for real hardware.
> - `gazebo` specifies that Gazebo should be used as the simulator.
>
> **On the first run, this will take a long time (10–20 minutes)** because it needs to compile the entire PX4 codebase. Subsequent runs are much faster because compiled files are cached.
>
> **What you will see:**
> - A lot of compilation output scrolling in the terminal — this is normal
> - Eventually, the Gazebo 3D simulation window will open with a drone on a runway
> - The terminal will show PX4 flight controller boot messages
>
> **Wait until the Gazebo window is fully open and the drone is visible before moving to Terminal 2.**

---

### Terminal 2 — Launch QGroundControl

#### Step 3 — Open a new terminal window

Open a brand new terminal window (press `Ctrl + Alt + T` or right-click the desktop and select "Open Terminal").

> **Do not use the same terminal** that is running the simulation — that terminal must stay open and running.

---

#### Step 4 — Run QGroundControl

```bash
cd ~/Downloads
./QGroundControl-x86_64.AppImage
```

> Navigates to the Downloads folder and launches QGroundControl, just as you did during the installation step.

---

### Step 5 — QGroundControl connects automatically

Once QGroundControl is open, it will **automatically detect and connect** to the PX4 SITL simulation running in Gazebo.

> **How does this work?** PX4 SITL broadcasts telemetry data on a local UDP port (default: `14550`). QGroundControl listens on this port by default. As soon as both are running on the same machine, they find each other automatically — no manual configuration is needed.
>
> **What you should see in QGroundControl:**
> - A map view with the simulated drone's location
> - Telemetry data (battery, GPS, mode, etc.) appearing in the toolbar
> - The drone icon appearing on the map

---

### Quick Reference: Both Terminals Side by Side

| Terminal 1 (Simulation) | Terminal 2 (QGroundControl) |
|---|---|
| `cd ~/PX4-Autopilot` | `cd ~/Downloads` |
| `make px4_sitl gazebo` | `./QGroundControl-x86_64.AppImage` |
| Keep open — runs Gazebo | Keep open — runs QGC |

---

> 🎉 **Enjoy your PX4 SITL Gazebo simulation with QGroundControl!**
>
> You now have a fully functional drone simulation environment. You can use QGroundControl to arm the drone, set flight modes, plan missions, and observe telemetry — all without any real hardware.




# ROS 2 Humble Installation (Ubuntu 22.04)

This project uses **ROS 2 Humble Hawksbill** for communication, robotics middleware, and integration with PX4 SITL, Gazebo, and MAVSDK.

ROS 2 provides:

- Real-time robot/drone communication
- DDS-based messaging system
- Sensor and telemetry streaming
- Offboard drone control
- AI and autonomous robotics integration
- Seamless PX4 ecosystem support

> Recommended OS: **Ubuntu 22.04 LTS**

---

# Install ROS 2 Humble

## 1️⃣ Setup Locale

```bash
sudo apt update && sudo apt install locales

sudo locale-gen en_US en_US.UTF-8

sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8

export LANG=en_US.UTF-8



---

# ROS 2 Communication Setup (Optional)

If you want to connect PX4 SITL with ROS 2 applications, install and run the **Micro XRCE-DDS Agent**.  
This agent acts as a bridge between PX4 uORB messages and ROS 2 DDS communication.

## What This Does

- Enables communication between PX4 and ROS 2
- Allows ROS 2 nodes to subscribe/publish PX4 topics
- Required for ROS 2 offboard control, telemetry, sensor streaming, and autonomous workflows
- Creates a DDS bridge over UDP on port `8888`

---

ROS 2 Communication Setup or Micro XRCE-DDS Agent Setup.

## Install Micro XRCE-DDS Agent

Open a new terminal and run:

```bash
git clone https://github.com/eProsima/Micro-XRCE-DDS-Agent.git
cd Micro-XRCE-DDS-Agent

mkdir build && cd build

cmake ..
make

sudo make install
sudo ldconfig /usr/local/lib/

To set up a local development environment, you will use a Podman/Docker
container. This will allow you to develop fully locally, without having to
connect to department machines. Compiling and running will (almost certainly)
be faster locally than remotely. However, just in case anything goes wrong with
the container, we have also published instructions for
[developing on our department server](Using-Departmental-Server).

**Disclaimer: This guide looks daunting, but rest assured that you will only need to set this up once. If you encounter any issue, please post on Ed or come see us in office hours**

# Setting up an OS Development Container (Recommended Weenix development method)
To run our environment, there are three main components you need to configure on your system:
- **An X11 Server**, which is a framework powering GUI applications in Linux. You will need this to view the Weenix terminal.
- **Docker or Podman**, which allows you to build and run the OS container, and run code in the course.
- **Visual Studio Code**, an IDE, which allows you to edit the code easily and incorporates lots of useful features such as [IntelliSense](https://code.visualstudio.com/docs/editor/intellisense).

Depending on your computer's OS, you will need to follow different instructions. 

## Step 1: X11 Server
*Shout out to Brown's CSCI 1680 Staff who wrote this [Container Setup guide](https://hackmd.io/@csci1680/container-setup), which helped a lot in writing this section of the guide.*

### MacOS
1. Download and install [XQuartz](https://www.xquartz.org/). Run the installer, and allow the app to make changes when prompted. You may need to log out and log back in to your system to apply changes.
2. Run XQuartz from the application menu. Once it opens, go to the menu bar at the top of your screen and select **XQuartz > Settings**. Go to the Security tab and check the box labeled "Allow connections from network clients". This will allow the container to connect to your X server.
3. You can now quit XQuartz; it should re-open automatically when you run Weenix.

### Windows
1. Download and install [VcXsrv](https://sourceforge.net/projects/vcxsrv/). Follow the instructions and use default settings.
2. There should be a new icon on your desktop "XLaunch". Click on it, and keep clicking Next in the bottom right of the window until the window disappears.
3. In the future, remember to run VcXsrv every time you need to run Weenix. You can do so by repeating step 2.

### Linux
If you are using Linux, you most probably already have an X server installed. You should just ensure that `xhost`, a tool used to control access to the X server, is installed.

You can check that by running:
`which xhost`

If the result is `xhost not found`, you will need to install this on your system. The command to do so varies across distributions; you can probably find the right one by Google-ing. If you need any help with this, feel free to post on Ed.

## Step 2: Install Docker/Podman
Whether you install Docker or Podman depends on your computer's architecture. On M1-M4 Macs, we've had better results at emulating x86_64 programs (such as Weenix) using Podman's virtual machines, as opposed to simply running a Docker container. 

### Installing Podman (Apply Silicon Macs ONLY)
1. Head to the [Podman website](https://podman.io), click the Download button and click "Podman Desktop for macOS". <br> 
<img width="300" alt="podman-dl" src="https://github.com/user-attachments/assets/ea802325-7611-420d-b0ed-556922eca225" /> <br>
2. Open the `.dmg` file you downloaded and drag and drop the app in the Applications folder.
3. From the Applications folder, run Podman Desktop. If the app prompts you to install "Podman", accept to do so. You can skip any other extension that the app suggests you to get.
4. When the extension finishes downloading, click the bottom left "Settings" icon, and head to the "Preferences" section (last section in the settings menu). There, search for "Rosetta". Switch the toggle off. 
<img width="929" alt="rosetta-toggle" src="https://github.com/user-attachments/assets/34b312b0-b89a-423e-9109-8f4ec07d4ac5" />

### Installing Docker (all other x86_64 computers)

#### Windows
1. Install [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install#install-wsl-command) (WSL) and the Ubuntu Linux distribution by opening PowerShell or Windows Command Prompt in administrator mode (right-clicking and selecting "Run as administrator") and running the `wsl --install` command. Then restart your computer.
2. Run `wsl -l -v` to see what distributions you have installed. If none go to the Windows store and install Ubuntu 24.04. If you encounter an error, make sure that the box Virtual Machine Platform is checked off within the Windows Features Control Panel
3. Install [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop).
4. Ensure the [WSL 2 back-end](https://aka.ms/vscode-remote/containers/docker-wsl2) is enabled: Right-click on the Docker taskbar item and select Settings. Check Use the WSL 2 based engine and verify your distribution is enabled under Resources > WSL Integration.

#### macOS
1. Install [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop)

#### Linux
1. Follow the [official install instructions for Docker CE/EE for your distribution](https://docs.docker.com/install/#supported-platforms). If you are using Docker Compose, follow the [Docker Compose directions](https://docs.docker.com/compose/install/) as well.
2. Add your user to the `docker` group by using a terminal to run: `sudo usermod -aG docker $USER`
3. Sign out and back in again so your changes take effect.

## Step 3: Set Up Visual Studio Code
Install [Visual Studio Code](https://code.visualstudio.com/), then install the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers). 

## Step 4: Setting Up the Container
1. Find the directory where you want to store your coursework, and [clone the `os-devcontainer` repository](https://github.com/CMPS-6770/os-devcontainer): <br> `git clone https://github.com/CMPS-6770/os-devcontainer`.
2. Navigate to the directory you just cloned `cd os-devcontainer`. If on Windows, launch WSL with the `wsl` command.
3. Run `cd container`, then `./build-container`. This command will build your Docker/Podman image, which may take a few minutes.
4. `cd ..`, then `./run-container` should run the container.

If you see something like `cmps6770-user@docker-desktop:~$`, you're good to go! You can now run any Linux commands from this command line. To exit the container, type `exit` or `Ctrl-D`.

## Using the Container
You might have noticed a directory called home inside of `os-devcontainer`. This is where the container’s home directory is mounted to. That means any changes made in one will be reflected in the other.

### 1. Cloning the stencil for an assignment
Whenever you clone an assignment, either clone it into `os-devcontainer/home`, or your home directory inside of the container (`/home/cmps6770-user`).

**Tip:** You can cache your GitHub credentials so you don’t have to enter them every time with the following command: <br>
`git config --global credential.helper store`

### 2. Starting the container
If you haven’t already, start your container with `./run-container`. This needs to be run from WSL if you are on Windows. Make sure the Docker Desktop app is running in the background.

### 3. Open the Assignment in VS Code
A neat feature of the Dev Container extension in VS Code is that you can connect to the container's console, as if you were running VS Code on it directly. To do so:

1. Launch VS Code
2. **If you are NOT using an Apple Silicon Mac, ignore this step**. Otherwise, you need to make sure the Dev Containers extension looks for Podman containers, instead of Docker containers (which is the default option): <br>
  2.1. In the bottom left of the page, click the cogwheel, then head to "Settings". <br> ![vscode-cogwheel](https://github.com/user-attachments/assets/9e4c5838-17a3-426c-bbc2-d33ed788add9) <br> 
  2.2. A window opens up. Look for "podman". In the "Dev › Containers: Docker Path" setting, change `docker` to `podman`. **Note that you might need to revert this when developing for another class which uses regular Docker containers.** ![dockerpath-setting](https://github.com/user-attachments/assets/1fd2e8ed-93f9-4fe5-8dda-121a04f65d8e) <br> 
  2.3. Exit the settings

3. Click the blue arrows button at the bottom left, then select "Attach to Running Container…", and choose the `os-devenv` container. <br>
<div style="display: flex; justify-content: space-between;">
    <img src="https://github.com/user-attachments/assets/81606b47-3f58-4df5-aee9-8e2e285af263" alt="vscode attach container step 1" width="49%">
    <img src="https://github.com/user-attachments/assets/4824f17e-2b8d-48ca-9e99-7fdd9c52ebf9" alt="vscode attach container step 2" width="49%">
</div>

4. Once it loads, hit File->Open Folder… and navigate to the assignment directory (e.g. `/home/cmps6770-user/weenix-amaus`)
5. Start coding!

**Tip:** If you are trying to use VS Code’s C/C++ extensions (autocomplete, syntax highlighting, etc.) and are seeing the following error: <br>
`cpptools client: couldn't create connection to server`

Run the following command from your home directory in the container: <br>
`sudo chmod -R 755 .vscode-server/extensions`

**✅ Congratulations, you've successfully set up the development environment. However, we highly recommend you take the time to learn how to [set up a connection with the departmental server](Using-Departmental-Server). If there are any bugs in the container later on, this will allow you to continue developing without interruption.**

# Other Methods
⚠️ We have not tested these methods in a while, so we cannot guarantee they still work. We **strongly recommend** using the container instead, or developing remotely on the department machines if you encounter issues with the former setup.

## Running Weenix Natively
If you run Linux on your laptop, you may be able to install QEMU and other dependencies to build and run Weenix. Run the following command to do so:

```
sudo apt-get install gcc gdb qemu-system make python3 python3-pyelftools cscope xterm bash grub-pc-bin xorriso mtools
```
If a package that is being installed is not available, please make a post on EdStem! 

If you use any other setup, we may not be able to provide support in resolving any issues that you might come across.

As always, if you run into any questions or problems, please don’t hesitate to reach out to us on EdStem. 

# FAQs/Troubleshooting

* If your cursor gets stuck within QEMU, you can hold `CTRL + ALT` to regain full control of the cursor and move it outside of QEMU.

* If you see the following error after running `./weenix -n`: 

```
QEMU error: Could not initialize SDL(No available video device) - exiting
```

Make sure that you have installed an X server as described in Step 1: X11 Server above. 

If this doesn't help, please feel free to make a post on EdStem! 

* If you see the following error after running `./weenix -n`: 

```
-bash: ./weenix: Permission denied
```
Run `chmod +x weenix` to fix it.

* If you see the following error after running `./weenix -n`: 

```
-bash: ./weenix: /bin/bash^M: bad interpreter: No such file or directory
```
Run `dos2unix weenix` to fix it.

* If you get an error saying:

```
gtk initialization failed
```

The solution depends on the OS you are running:

- On **macOS**, go to another terminal (outside your container/SSH) and type `xhost +localhost`. If it still doesn't work, make sure you ticked the "Allow connections from network clients" option in XQuartz (see ["Developing Locally"](Developing-Locally-Guide))
- On **Linux**, if you are using the container, exit it and open `docker-run-container.sh` in your favorite text editor. Change the third to last line from `-e DISPLAY=host.docker.internal:0 \` to:

```
-e DISPLAY=:1 \
```

- On **Windows**, make sure VcXsrV is open.

If none of these work, please post on Ed or reach out in hours.
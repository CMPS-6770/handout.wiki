One of the first things you will need to do is set up your development
environment. There are two ways to go about this, setting up a connection
to a departmental development server for our class or setting up a local
development environment. Below are links to guides for each of these options.

We recommend developing locally if possible. If not, our development server is
a good backup option.

Even if you are able to develop locally, we still highly recommend going through
the setup to use our departmental server. Its a good idea to have this option
ready to go in case you have any issues with your own computer at any point
during the semester.

In either case, there is one piece of setup that is common to both local or
remote development. You will need to install an X11 Server on your local machine
to see Weenix when it runs.

## X11 Server Setup

As mentioned above, you will need an X11 server installed on your local machine
to see Weenix when you run it. 

### MacOS
1. Download and install [XQuartz](https://www.xquartz.org/). Run the installer, and allow the app to make changes when prompted. You may need to log out and log back in to your system to apply changes.
2. Run XQuartz from the application menu. Once it opens, go to the menu bar at the top of your screen and select **XQuartz > Settings**. Go to the Security tab and check the box labeled "Allow connections from network clients". This will allow the container to connect to your X server.
3. You can now quit XQuartz; it should re-open automatically when you run Weenix.
4. Open a terminal locally on your mac and run the command `xhost +localhost`.
You may (likely will) need to rerun this command every time you reboot your 
computer for the X11 connection to work.

### Windows
1. Download and install [VcXsrv](https://sourceforge.net/projects/vcxsrv/). Follow the instructions and use default settings.
2. There should be a new icon on your desktop "XLaunch". Click on it, and keep clicking Next in the bottom right of the window until the window disappears.
3. In the future, remember to run VcXsrv every time you need to run Weenix. You can do so by repeating step 2.

### Linux
If you are using Linux, you most probably already have an X server installed. You should just ensure that `xhost`, a tool used to control access to the X server, is installed.

You can check that by running:
`which xhost`

If the result is `xhost not found`, you will need to install this on your system. The command to do so varies across distributions; you can probably find the right one by Google-ing. If you need any help with this, feel free to post on Ed.

### Troubleshooting

If you get an error saying:

```
gtk initialization failed
```

The solution depends on the OS you are running:

- On **macOS**, go to another terminal (outside your container/SSH) and type `xhost +localhost`. If it still doesn't work, make sure you ticked the "Allow connections from network clients" option in XQuartz (see ["Developing Locally"](Developing-Locally-Guide))
- On **Windows**, make sure VcXsrV is open.

If none of these work, please post on Ed or reach out in hours.

---

If you see errors concerning xterm when you try to run weenix in gdb:

```
amaus@itcsamaus1p01:~/os/weenix-amaus$ ./weenix -n -d gdb
QEMU is listening for GDB connections on port 57324
/usr/bin/gdb
Starting vncviewer listening on port 30110 for qemu
xterm: Xt error: Can't open display:
xterm: DISPLAY is not set
GNU gdb (GDB) Rocky Linux 8.2-20.el8.0.1
```

You do not have X11 forwarding enabled for this ssh session. 

Log out of the server and ssh back in, passing the `-Y` flag to ssh:

`ssh -Y <username>@cmps-lab.cs.tulane.edu`

## Development Environment Guides

Once you have X11 installed, you should then proceed to the rest of your setup:

- [Developing Locally Guide](Developing-Locally-Guide)
- [Using Departmental Server](Using-Departmental-Server)
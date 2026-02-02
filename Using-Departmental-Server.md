We have configured a departmental server which you can use to develop the
projects for this course. This is the guide for connecting to it and ensuring
that you are setup to do Weenix development on it.

## First, install an X11 Server on your local machine

An X11 server is necessary to see the Weenix QEMU window when it is run.

Follow the instructions in [Development Environment#X11 Server Setup](Development-Environment#X11-Server-Setup) to install an X11 server on your
local machine.

> This step is not strictly necessary for uthreads development, but you will
definitely need to do it before you can develop Weenix.

## SSH

You can develop remotely on our departmental server by ssh'ing into it, cloning
your project(s) onto it, and compiling and running there.

When you run Weenix on the server, the QEMU window displaying Weenix will be
forwarded to the X11 server running on your local machine so that window can
be displayed locally. For this to work, you will need to ssh into the server
with X11 forwarding enabled (you also need an X11 server installed locally, but
we presume you've already followed the instructions linked above.) 

Following the instructions below, you will by default forward X11 windows.

### Mac/Linux

Use your regular terminal to SSH into the server using the following command:

`ssh -Y <tulanelogin>@cmps-lab.cs.tulane.edu` 

The `-Y` flag enables X11 forwarding and is case sensitive. 

### Windows

We recommend that you install and use [PuTTY](https://www.putty.org/).

When you launch PuTTY
1) Enter `cmps-lab.cs.tulane.edu` as the hostname. 
2) Edit the PuTTY session settings to enable X11 Forwarding: 
    - In the "PuTTY Configuration" window, Category > Connection > SSH > X11 > Enable X11 Forwarding.

Now you can connect to the server. You will be prompted for your username and password for authentication.

### SSH username and password

Your username and password are your standard tulane username and password.

### Pro-tip: set up passwordless authentication

To do this

1) Generate ssh keys on your host machine.
    - In a terminal (powershell on windows) on your host machine run the command `ssh-keygen`.
    - You will be prompted for a location to store the keys, and then
    for a passphrase for your keys. Having a passphrase is more secure, but not necessary and would require you to configure an ssh agent on your host machine. You can hit enter through all these prompts, using the default location and no passphrase.
2) Copy your public key to the server.
    - On Mac/Linux
        - use the command `ssh-copy-id <tulanelogin>@cmps-lab.cs.tulane.edu`
    - On Windows
        - Navigate into the `.ssh` directory in your home directory
        - Open your public key (the file that ends in the `.pub` extension) using notepad
        - Copy the contents of the file
        - SSH into the server, on the server:
            - `mkdir -p ~/.ssh`
            - `touch ~/.ssh/authorized_keys`
            - `chmod 700 ~/.ssh`
            - `chmod 600 ~/.ssh/authorized_keys`
            - Open the file `~/.ssh/authorized_keys` using vi (could also use nano if familiar) and paste your public key into that file (at the bottom if there are already entries in it). If you are unfamiliar with vi, ask gemini how to edit and close a file using vi.
        - Now, the next time you ssh into the server, authentication should be automatic and you will not be prompted for your password.

**Don't forget,** in order to connect to this department machine, you must be connected to
[Tulane's VPN](https://it.tulane.edu/virtual-private-network-vpn).

### Essential Server config (!)
Once connected to the server, before running weenix, you need to update your 
PATH variable to point to the location of a critical piece of software (qemu).

Add the following line to the end of your `~/.bashrc` file:

`export PATH=$PATH:/usr/libexec`

Then exit and log back into the server. Now you are all set to run Weenix.

## Running Weenix

To run Weenix and see it on your local machine, once you have performed the
[X11 Server Setup](Development-Environment#X11-Server-Setup), ssh into the
server with X11 forwarding enabled (using the `'-Y'` flag, see 
[SSH instructions](Using-Departmental-Server#SSH)). Navigate into your weenix
repository, ensure that weenix is compiled, then run:

`./weenix -n`

![weenix on server](./figures/weenix-server.png)

Note: You won't have much to display in the Weenix window until you implement 
enough of the Procs assignment so that Weenix does not panic.

## Using GDB

To run gdb, ssh'd into the with X11 enabled, ensure that you are in your
weenix repository and that weenix is compiled.

The issue the command:

`./weenix -d gdb`

If you see a "Failed to connect..." window,

![weenix gdb failed to connect](./figures/weenix-gdb-1.png)

wait until a qemu-kvm window pops up:

![weenix gdb qemu-kdm](./figures/weenix-gdb-2.png)

Once this window pops up, then click on yes for the first window 
("Attempt to reconnect?").

This will then allow the qemu window to be displayed and gdb will launch with
weenix running.

![weenix gdb launched](./figures/weenix-gdb-3.png)

## VSCode SSH and Weenix

You can use VSCode to connect to our departmental server through `ssh`. See
the Our Development Server page in Module 0 of canvas.

Note that while you can directly edit the files through VSCode, you will not
be able to run Weenix through the VSCode terminal due to the need for X11
forwarding. **You must open a separate terminal window and SSH into our
departmental server with X11 forwarding enabled. You will run Weenix through 
this terminal.**

# Troubleshooting

If you get an error saying:

```
gtk initialization failed
```

The solution depends on the OS you are running:

- On **macOS**, go to another terminal (outside your container/SSH) and type `xhost +localhost`. If it still doesn't work, make sure you ticked the "Allow connections from network clients" option in XQuartz (see ["Developing Locally"](Developing-Locally-Guide))
- On **Windows**, make sure VcXsrV is open.

If none of these work, please post on Ed or reach out in hours.
Below are some common issues and guides to troubleshooting them. If you run
into a different issue, or these solutions don't work, please post on EdStem or
reach out in office hours.

# qemu-kvm: command not found

If you are working on the Departmental server and see the following error after
running `./weenix -n`:

```
Starting vncviewer listening on port 21559 for qemu
./weenix: line 96: qemu-kvm: command not found
```

You need to add the location of `qemu-kvm` to you path. 

See the [Essential Server Config](Using-Departmental-Server#essential-server-config-)
section of the Departmental Server Guide.

# Cursor stuck in QEMU

If your cursor gets stuck within QEMU, you can hold `CTRL + ALT` to regain full control of the cursor and move it outside of QEMU.

# QEMU SDL error

If you see the following error after running `./weenix -n`: 

```
QEMU error: Could not initialize SDL(No available video device) - exiting
```

Make sure that you have installed an X server as described in the [X11 Server Setup](Development-Environment#x11-server-setup) instructions. 

# ./weenix: Permission denied

If you see the following error after running `./weenix -n`: 

```
-bash: ./weenix: Permission denied
```

Run `chmod +x weenix` to fix it.

# Weenix bad interpreter error

If you see the following error after running `./weenix -n`: 

```
-bash: ./weenix: /bin/bash^M: bad interpreter: No such file or directory
```

Run `dos2unix weenix` to fix it.

# gtk initialization failed

If you get an error saying:

```
gtk initialization failed
```

The solution depends on the OS you are running:

- On **macOS**, go to another terminal (outside your container/SSH) and type `xhost +localhost`. If it still doesn't work, make sure you ticked the "Allow connections from network clients" option in XQuartz (see the [X11 Server Setup](Development-Environment#x11-server-setup) instructions)
- On **Windows**, make sure VcXsrV is open.
- On **Linux**, if you are using the container, exit it and open `docker-run-container.sh` in your favorite text editor. Change the third to last line from `-e DISPLAY=host.docker.internal:0 \` to: `-e DISPLAY=:1 \`

# Weenix gdb: xterm issues, No module named 'weenix'

If you see errors concerning xterm when you try to run weenix in gdb:

```
amaus@itcsamaus1p01:~/os/weenix-amaus$ ./weenix -n -d gdb
QEMU is listening for GDB connections on port 57324
/usr/bin/gdb
Starting vncviewer listening on port 30110 for qemu
xterm: Xt error: Can't open display:
xterm: DISPLAY is not set
GNU gdb (GDB) Rocky Linux 8.2-20.el8.0.1
...
GDB connecting to QEMU through port: 60538
Traceback (most recent call last):
  File "<string>", line 8, in <module>
gdb.error: localhost:60538: Interrupted system call.
preinit.gdb:14: Error in sourced command file:
Error while executing Python code.
Traceback (most recent call last):
  File "/home/amaus/student-repos/weenix/weenix-sleff22/kernel/mm/page.py", line 3, in <module>
    import weenix
ModuleNotFoundError: No module named 'weenix'
...
```

The issue is with X11 forwarding.

0. If you are attemping to run weenix through a VSCode terminal, it will not
work. Open up a terminal outside of VSCode and try again.

1. Ensure you have followed the [X11 Server Setup](Development-Environment#x11-server-setup) instructions.

2. If you are working on our development server, ensure that you SSH'd into it
with X11 forwarding enabled. See [SSH instructions](Using-Departmental-Server#ssh)
in our Departmental Server Guide.

3. If neither of the above resolve the issue, you may need to set your `DISPLAY`
environment variable on the server. It should be `localhost:10.0`. Check its
value with `echo $DISPLAY`. If it is not set, run the command
`export DISPLAY=localhost:10.0`.

If none of these work, please post on EdStem!

# QEMU window stays open after exiting Weenix

If the QEMU window stays open after exiting Weenix and you are unable to
close it using the x for the QEMU window, run `pkill qemu` in the same terminal
you ran Weenix in.

> Pro-tip: when using gdb, if you issue SIGINT (`CTRL-c`) before quitting gdb,
the QEMU window will close when you quit gdb.

# gdb: Failed to connect to "localhost..." window

If you see the following window when using gdb on the server,

![weenix gdb failed to connect](./figures/weenix-gdb-0.png)

this isn't an error. See the [Using GDB](Using-Departmental-Server#using-gdb)
section on our departmental server guide.
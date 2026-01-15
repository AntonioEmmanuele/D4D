1- How to build ( from this folder in terminal Readme.txt )
    docker build -t gui_example:latest .

2- How to run, with the exception of docker CMD:

Command: 
    docker run -it --rm \
    -e DISPLAY=$DISPLAY \
    -e WAYLAND_DISPLAY=$WAYLAND_DISPLAY \
    -e XDG_RUNTIME_DIR=$XDG_RUNTIME_DIR \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -v "$(pwd)/shared:/workspace/shared_dir" \
    gui_example:latest

Explanation:

Runs a docker command in autoremove (--rm), by launching a shell (-it). The command also:
1- Forwards some environmental variables to the display (-e sets the variable inside the container as the one of the current OS)
    E.g. -e DISPLAY=$DISPLAY sets the variable display inside the container at the same value of the DISPLAY variable in your system ($DISPLAY)
2- Shares some folders (-v):

-v "$(pwd)/shared:/workspace/shared_dir"

Mounts the current shared to the directory /workspace/shared_dir inside the container.

Demo ( once runned the container.):

To test if the GUI works and the shared dir work, (from the workspace folder) open the container and run gedit /shared_dir/hello_world.txt.
If all is working, you can write inside the file and, after exiting the container, you will see the changes into the txt ! 
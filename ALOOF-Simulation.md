## Installation

The simulation for ALOOF is provided by the [STRANDS Project](http://strands.acin.tuwien.ac.at). To install and run the simulator under Ubuntu 14.04 with ROS Indigo, do the following:

1. Setup the STRANDS release apt-get repository by following the [STRANDS release instructions](https://github.com/strands-project-releases/strands-releases/wiki).

2. Install the MORSE-based simulator and relevant dependencies by running `sudo apt-get install ros-indigo-strands-desktop`.

## First Time Setup

### Datacentre

Much of our code relies on having an instance of [MongoDB]() running. The **first time** you want to run the system, create a directory for it to use, e.g. `mkdir -p $HOME/datacentres/aloof`.

### Topological Map

If you wish to use the topological map in your system, you will need to add this to your datacentre **before the first time** you want to run the whole system. To do this, do the following:

```bash
# Datacentre, with the path you created earlier
roslaunch mongodb_store mongodb_store.launch db_path:=$HOME/datacentres/aloof
# Insert pre-made topological map 
rosrun topological_utils insert_map.py  `rospack find strands_morse`/aloof/maps/aloof.tplg aloof aloof
```

## Simulation start-up

Run the following in *separate terminals*:

```bash
roscore
# Datacentre, with the path you created earlier
roslaunch mongodb_store mongodb_store.launch db_path:=$HOME/datacentres/aloof
# Simulator
roslaunch strands_morse aloof_morse.launch
# UI components (which allow the navigation components below to interact with the user if necessary)
roslaunch strands_bringup strands_ui.launch
# Continuous and topological navigation
roslaunch strands_bringup strands_navigation.launch map:=`rospack find strands_morse`/aloof/maps/cropped.yaml no_go_map:=`rospack find strands_morse`/aloof/maps/cropped.yaml topological_map:=aloof
```

You can then visualise things with:

```bash
rviz -d  `rospack find strands_morse`/aloof/launch/aloof.rviz
```



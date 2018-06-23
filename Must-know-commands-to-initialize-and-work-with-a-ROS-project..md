## Initializing a workspace 
Firstly, you need to initialize a workspace and a source folder under it.
```
user@hostname$ mkdir -p {workspace_name}/src 
user@hostname$ cd {workspace_name}/src
user@hostname$ catkin_init_workspace
```
To create skeletal workspace files,
```
user@hostname$ cd {workspace_name}
user@hostname$ catkin_make
```
You need to now configure your system to use this workspace
```
user@hostname$ source devel/setup.bash
```
Thats it! You have your own workspace. Now you can put all your source code within the `src/` folder.
> TODO: Create a bash alias to automate this entire process with possible parameters: workspace_name and directory.
## Running the ROS-Core
Open a new terminal tab and run this command:
```
user@hostname$ roscore
```
## Running nodes
Questions to ask yourself when you are about to run a node:
1. Do you have the correct workspace sourced?
`source {workspace_name}/devel/setup.bash`
2. Is the script executable?
`chmod u+x {node_code}.py`

Finally you can run the node by
```
user@hostname$ rosrun {package_name} {node_code}.py
```
> TODO: 
> 1. Can we think of a script that will auto source the current workspace newly to capture any change?
> 2. If a python script is not executable, can we create a hook to automatically do that?
## Adding custom `msg` types
# ROS msg

## ROS Primitive Message Types
ROS type | Serialization | C++ type | Python type
---|---|---|---
bool | Unsigned 8-bit integer | uint8_t | bool
int8 | Signed 8-bit integer | int8_t | int
uint8 | Unsigned 8-bit integer | uint8_t | int
int16 | Signed 16-bit integer | int16_t | int
uint16 | Unsigned 16-bit integer | uint16_t | int
int32 | Signed 32-bit integer | int32_t | int
uint32 | Unsigned 32-bit integer | uint32_t | int
int64 | Signed 64-bit integer | int64_t | long
uint64 | Unsigned 64-bit integer | uint64_t | long
float32 | 32-bit IEEE float | float | float
float64 | 64-bit IEEE float | double | float
string | ASCII string | std::string | string
time | secs/nsecs unsigned 32-bit ints | ros::Time | rospy.Time

## Creating custom `msg`
1. A new message type is always defined in the `msg/` folder of a package.
2. The file has the `.msg` extension.
3. Ensure the package is [setup](#msg-setup) to be able to compile these new messages.
3. It is required to run `catkin_make` after making an modification to the `msg` to ensure the message type is available for use.

## <a name="msg-setup"></a>Package setup for creating custom `msg` types.
1. Add the following lines to `package.xml` of your package:
```
<build_depend>message_generation</build_depend>
<exec_depend>message_runtime</exec_depend>
```
> If you are using V1.0 of `package` then you will have to use `<run_depend>` instead of `<exec_depend>`
2. In `CMakeLists.txt` make the following changes:
    * Tell catkin to find the `message_generation` package.
    ```
    find_package(catkin REQUIRED COMPONENTS
        roscpp
        rospy
        std_msgs
        message_generation   # Add message_generation here, after the other packages
    )
    ```
    * Tell catkin we will use messages at runtime
    ```
    catkin_package(
        CATKIN_DEPENDS message_runtime   # This will not be the only thing here
    )
    ```
    * Tell catkin while message files we want to compile
    ```
    add_message_files(
        FILES
        {MessageFileName}.msg
    )
    ```
    * Uncomment `generate_messages`
    ```
    generate_messages(
        DEPENDENCIES
        std_msgs
    )
    ```

As always, do not forget to run `catkin_make` in the workspace source folder.
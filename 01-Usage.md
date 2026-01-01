## Usage

This section details how to build the workspace, bring up the robot hardware interface, and manage controllers at runtime.

### 1. Build and Setup
After adding new features or modifying the code, you must rebuild the package and source the environment.

*   **`--packages-select`**: Builds only the specified package to save time.
*   **`--symlink-install`**: Installs via symbolic links, allowing changes to Python scripts or configuration files to take effect without rebuilding.

```bash
# Build the specific controller package
colcon build --packages-select franka_low_level_controller --symlink-install

# Source the setup script (required in every new terminal)
source install/setup.bash
```

### 2. Bringup (Hardware Interface)
Launch the main driver to connect to the robot, start the `controller_manager`, and load the default controller.

```bash
ros2 launch franka_bringup example.launch.py \
  controller_name:=position_controller \
  load_gripper:=true
```
*   **`controller_name`**: Sets the controller to be activated automatically upon startup (e.g., `position_controller`).
*   **`load_gripper`**: Set to `true` to enable the gripper hardware interface.

### 3. Controller Management
Since the robot runs under a specific namespace (e.g., `/FK3_01`), you must specify the **Controller Manager** node explicitly when using CLI tools.

#### 3.1 Check Controller Status
To list all loaded controllers and check their status (active/inactive):

```bash
ros2 control list_controllers -c /FK3_01/controller_manager
```

#### 3.2 Load Secondary Controllers
You can load and activate additional controllers (like the gripper controller) at runtime without restarting the robot driver.

**Example: Loading the Gripper Controller**
```bash
ros2 control load_controller gripper_controller \
  --set-state active \
  -c /FK3_01/controller_manager
```

*   **`--set-state active`**: Configures and activates the controller immediately after loading.
*   **`-c /FK3_01/controller_manager`**: Specifies the target controller manager. **Note:** Ensure this matches the namespace of your robot.
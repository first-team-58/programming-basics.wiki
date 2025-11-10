## Table of Contents
1. [What is Driver Station](#what-is-driver-station)
2. [Driver Station Basics and Log Files](#driver-station-basics-and-log-files)
3. [Enabling/Disabling Protocol](#enablingdisabling-protocol)
4. [Radio Programming](#radio-programming)
5. [Where is Code Stored for Each Robot](#where-is-code-stored-for-each-robot)
6. [How is Code Deployed](#how-is-code-deployed)
7. [AdvantageKit Advanced Logging](#advantagekit-advanced-logging)

---

## What is Driver Station

### Overview
The **FRC Driver Station** is the official software application provided by FIRST Robotics Competition that serves as the primary interface between human operators and the robot during competition and practice.

### Key Functions

#### 1. **Robot Control Interface**
- Enables/disables the robot during matches
- Switches between operational modes:
  - **TeleOperated (Teleop)** - Driver control mode
  - **Autonomous (Auto)** - Robot runs pre-programmed routines
  - **Test** - Component testing mode
  - **Practice** - Simulates match timing for practice

#### 2. **Communication Hub**
- Establishes and maintains connection between the driver laptop and the roboRIO
- Monitors network connection status in real-time
- Displays latency and packet loss information

#### 3. **Input Device Management**
- Detects and configures joysticks, gamepads, and other USB controllers
- Maps controller inputs to robot functions
- Shows live input values from all connected devices

#### 4. **Safety & Compliance**
- Enforces FMS (Field Management System) protocols during competition
- Implements emergency stop functionality
- Manages battery voltage monitoring and warnings
- Enforces enable/disable timing restrictions

#### 5. **Diagnostics & Monitoring**
- Displays console output and error messages from robot code
- Shows robot battery voltage
- Reports CAN bus utilization
- Displays robot code status (running, crashed, etc.)

### Connection Requirements

For the Driver Station to connect to the robot, you need:

1. **Proper Network Configuration**
   - Team number configured in Driver Station
   - Robot radio programmed with team number
   - Laptop connected to robot network (via WiFi or ethernet)

2. **Robot-Side Requirements**
   - roboRIO powered on and booted
   - Robot code deployed to roboRIO
   - Network connection between roboRIO and radio

3. **FMS Connection (Competition Only)**
   - Robot connected to field network
   - Driver Station connected to field network
   - Proper firewall settings on laptop

### Common Issues & Troubleshooting

#### Robot Won't Enable
- Check that robot code is running (green indicator)
- Verify communications are established
- Ensure battery voltage is sufficient (>12V recommended)
- Check for code crashes in the console

#### Loss of Communication
- Verify radio is powered and programmed correctly
- Check ethernet cable connections
- Confirm firewall isn't blocking FRC ports (1735, 1740, 5800-5810)
- Restart Driver Station software

#### Controller Not Detected
- Try different USB ports
- Check USB cable quality
- Reinstall device drivers
- Test controller with different software

### Best Practices

1. **Always check diagnostics before enabling**
   - Verify all status lights are green
   - Check battery voltage (should be >12.5V for practice)
   - Review console for errors or warnings

2. **Use Practice Mode for testing**
   - Simulates match timing (15s auto + 2:15 teleop)
   - Helps drivers prepare for real match conditions

3. **Monitor the console**
   - Watch for error messages
   - Check for warnings about disconnected devices
   - Note CAN bus utilization (should be <90%)

4. **Keep Driver Station updated**
   - Update at the start of each season
   - Check for mid-season updates from NI/FIRST
   - Ensure it matches the robot image version

### System Requirements

- **Operating System:** Windows 10/11 (64-bit)
- **RAM:** 4GB minimum, 8GB recommended
- **Disk Space:** 2GB for installation
- **Network:** WiFi adapter or Ethernet port
- **USB Ports:** At least 2 (for controllers)

---

## Driver Station Basics and Log Files

### Overview
Beyond the basic enable/disable functionality, the Driver Station captures critical data during robot operation and provides powerful tools for debugging, performance analysis, and compliance verification.

### Driver Station Tabs

#### **Operation Tab**
The main control interface covered in the previous section.

#### **Diagnostics Tab**
Provides detailed information about robot systems:

- **CAN Device Status**
  - Lists all devices on the CAN bus
  - Shows firmware versions
  - Indicates device health (green/red status)
  - Reports CAN bus utilization percentage

- **Robot Network Information**
  - IP addresses (roboRIO, radio, Driver Station)
  - Ping times and packet loss
  - Bandwidth usage
  - Network adapter status

- **Power Distribution**
  - Individual channel current draw
  - Total current consumption
  - Voltage levels
  - Brownout protection status

#### **USB Devices Tab**
- Shows all connected USB controllers
- Displays button/axis assignments
- Real-time input visualization
- Allows remapping of controller order

#### **Setup Tab**
Configuration options:
- Team number entry
- Dashboard type selection (LabVIEW, Shuffleboard, Glass, SmartDashboard)
- Game data override (for testing)
- Practice mode timing configuration

### Log Files

#### **What Gets Logged**
The Driver Station automatically records:

1. **Event Log** (`.dsevents` file)
   - Enable/disable timestamps
   - Mode changes (auto/teleop/test)
   - Communication status changes
   - Battery voltage readings
   - Error and warning messages
   - Code crashes and restarts

2. **Data Log** (`.dslog` file)
   - Joystick inputs (all axes and buttons)
   - Robot mode state
   - Battery voltage over time
   - Trip time (time robot was powered)
   - Communication quality metrics

3. **PCap Network Capture** (`.pcap` file - optional)
   - Full network packet capture
   - Used for advanced debugging
   - Must be enabled manually

#### **Log File Locations**

**Default Path:**
```
C:\Users\[Username]\FRC Driver Station\Logs\
```

**File Naming Convention:**
```
FRC_[YYYYMMDD]_[HHMMSS].dsevents
FRC_[YYYYMMDD]_[HHMMSS].dslog
```

**Example:**
```
FRC_20251110_143527.dsevents
FRC_20251110_143527.dslog
```

#### **Reading Log Files**

**Using Driver Station Log Viewer:**
1. Open Driver Station
2. Click **USB/Setup** tab
3. Click **View Logs** button
4. Select the log file to view
5. Review timeline of events

**Log Viewer Features:**
- Timeline visualization
- Filter by event type (errors, warnings, info)
- Search functionality
- Export to CSV for analysis
- Match video playback sync (if available)

**Using AdvantageScope (Recommended for AdvantageKit teams):**
- Import `.dslog` files directly
- Correlate with robot code logs
- Visualize joystick inputs over time
- Overlay multiple log sources
- Export charts and graphs

### Common Log Analysis Tasks

#### **Debugging Match Issues**

**Scenario:** "Robot stopped responding mid-match"

1. Open the match log file
2. Find the timestamp when issue occurred
3. Look for:
   - Communication dropouts
   - Battery brownouts (voltage < 6V)
   - Code crashes or restarts
   - CAN bus errors

#### **Analyzing Battery Performance**

**Scenario:** "Need to know if battery needs replacement"

1. Open log file from practice session
2. Graph battery voltage over time
3. Check for:
   - Steep voltage drops during high-load operations
   - Voltage below 12V when idle
   - Brownouts during operation
   - Recovery time after high-current draw

#### **Verifying Autonomous Routine**

**Scenario:** "Did autonomous run the full 15 seconds?"

1. Open log file from match
2. Filter for mode changes
3. Verify:
   - Autonomous started at correct time
   - Mode lasted full duration
   - No unexpected mode switches
   - No communication loss during auto

#### **Joystick Input Analysis**

**Scenario:** "Driver says controls felt unresponsive"

1. Load log in AdvantageScope or Log Viewer
2. View joystick axis/button timeline
3. Check for:
   - Input lag or delays
   - Unexpected neutral positions
   - Button press/release timing
   - Controller disconnections

### Best Practices for Log Management

#### **During Competition**

1. **Clear old logs before event**
   - Free up disk space
   - Easier to find match logs
   - Back up important logs first

2. **Label important matches**
   - Rename log files with match number
   - Example: `QM15_FRC_20251110_143527.dslog`
   - Add notes about issues encountered

3. **Immediate post-match review**
   - Check logs right after match
   - Document any anomalies
   - Share with pit crew if hardware issues found

4. **Export to USB regularly**
   - Back up logs to USB drive
   - Prevents data loss if laptop crashes
   - Allows sharing with mentors/other teams

#### **During Practice**

1. **Review logs weekly**
   - Track battery performance trends
   - Identify recurring issues
   - Validate code changes

2. **Compare before/after code changes**
   - Log performance with old code
   - Log performance with new code
   - Verify improvements are real

3. **Test failure scenarios**
   - Intentionally disconnect devices
   - Simulate brownouts
   - Document recovery behavior

### Log File Troubleshooting

#### **Logs Not Being Created**

**Causes:**
- Insufficient disk space
- Write permissions issues
- Driver Station not properly installed

**Solutions:**
1. Check available disk space (need >1GB)
2. Run Driver Station as administrator
3. Verify log directory exists
4. Reinstall FRC Game Tools if needed

#### **Logs Missing Data**

**Causes:**
- Robot never fully connected
- Driver Station crashed during session
- File corruption

**Solutions:**
1. Check event log for connection status
2. Look for backup/temp log files
3. Use file recovery tools if critical

#### **Can't Open Log Files**

**Causes:**
- Wrong application selected
- Corrupted file
- Incompatible Driver Station version

**Solutions:**
1. Use Driver Station Log Viewer (built-in)
2. Update to latest Driver Station version
3. Try opening in AdvantageScope as alternative

### Integration with AdvantageKit

For teams using AdvantageKit (like Team 58):

**Synchronized Logging:**
- Driver Station logs (`.dslog`) contain DS-side data
- AdvantageKit logs (`.wpilog`) contain robot-side data
- Both use synchronized timestamps
- Can be viewed together in AdvantageScope

**Workflow:**
1. Practice/compete with robot
2. Download `.wpilog` from roboRIO (via USB or network)
3. Copy `.dslog` from Driver Station laptop
4. Open both in AdvantageScope
5. Analyze with full data correlation

**Benefits:**
- See joystick inputs alongside robot responses
- Correlate communication issues with robot behavior
- Verify sensor readings match expectations
- Debug timing issues with microsecond precision

### Key Takeaways

✅ **Always check logs after matches** - They contain critical diagnostic data  
✅ **Back up competition logs** - You'll want them for post-season analysis  
✅ **Learn to read voltage graphs** - Battery health is visible in the data  
✅ **Use AdvantageScope for advanced analysis** - Far more powerful than built-in viewer  
✅ **Document issues immediately** - Add notes to log files while memory is fresh  

---

## Enabling/Disabling Protocol

### 1. Announcement: "ENABLING!"

**⚠️ CRITICAL SAFETY REQUIREMENT:**

Before enabling the robot, the person at the Driver Station **MUST loudly announce "ENABLING!"** to alert anyone near the robot.

- **Why:** Prevents injuries from unexpected robot movement
- **When:** Every single time before clicking enable
- **How:** Yell loudly enough for everyone in the area to hear
- **Wait:** 1-2 seconds after announcing for people to acknowledge and clear the area

### 2. Emergency Stop - Practice Conditions

During practice/pit testing, you can manually disable the robot using keyboard shortcuts:

**Normal Disable:**
- **Key:** `Enter` or `Return`
- **Effect:** Cleanly disables robot
- **Recovery:** Can re-enable immediately
- **Use for:** Normal testing, switching modes, controlled stops

**Emergency Stop:**
- **Key:** `Space Bar`
- **Effect:** **EMERGENCY SHUTDOWN** - Immediately disables robot
- **Recovery:** **REQUIRES ROBOT REBOOT** - Must power cycle roboRIO
- **Use for:** True emergencies only (robot out of control, safety hazard)

### 3. Emergency/Auto Stop - Competition

During competition matches, each driver station has two physical button devices:

**A-Stop Button (Yellow Physical Device):**
- **Appearance:** Yellow physical button device at the driver station
- **Effect:** Stops the robot **only during autonomous period**
- **When to use:** If autonomous is malfunctioning or running incorrectly
- **Recovery:** Robot will automatically transition to teleop when autonomous period ends
- **Note:** Only works during autonomous - has no effect during teleop

**E-Stop Button (Gray Physical Device):**
- **Appearance:** Gray physical button device at the driver station
- **Also:** Press `Space Bar` on keyboard (software E-Stop)
- **Effect:** **IMMEDIATE EMERGENCY SHUTDOWN** - Completely disables robot regardless of match state
- **Recovery:** **REQUIRES ROBOT REBOOT** - Must power cycle roboRIO
- **When to use:** Only for true emergencies (robot out of control, safety hazard, danger to people/equipment)
- **Consequence:** Match is typically over, requires referee discussion

**FMS Auto-Control:**
- Enable/disable buttons are **grayed out** during matches - you cannot manually control them
- FMS (Field Management System) automatically enables/disables the robot
- Match progression: Auto Enable → Auto Disable → Teleop Enable → Match End (Disable)

**Key Differences:**
- **A-Stop (Yellow button):** Stops robot during autonomous only, auto-recovers to teleop
- **E-Stop (Gray button or Space):** Complete shutdown anytime, requires reboot, use only in true emergencies
- **Practice:** You control enable/disable manually (remember to yell "ENABLING!")
- **Competition:** FMS controls enable/disable automatically (no announcement needed)

---

## Radio Programming

### Overview
The robot radio (VH-109 Vivid Hosting) provides WiFi connectivity between the Driver Station and the robot. It must be programmed with your team number to work correctly. Configuration is done through a web interface, not a desktop application.

### Requirements
- Laptop with ethernet port and web browser
- Ethernet cable
- VH-109 radio powered (via PoE injector or robot battery)
- Team number

### Programming Steps

1. **Connect Hardware**
   - Connect ethernet cable from laptop to radio's **DS port**
   - Power the radio (PoE injector or battery via Weidmuller connectors)
   - Wait for radio to boot (PWR LED solid, SYS LED blinking slowly)

2. **Access Web Configuration**
   - Open a web browser
   - Navigate to **http://radio.local/**
   - Configuration page should load (see Troubleshooting if it doesn't)

3. **Update Firmware (if needed)**
   - Check firmware version at bottom of page
   - If version is below 1.3.0, update firmware:
     - Download latest firmware from [Vivid-Hosting firmware releases](https://frc-radio.vivid-hosting.net/miscellaneous/firmware-releases)
     - Copy the SHA-256 checksum and paste into "Checksum" box
     - Click "Browse..." and select downloaded firmware file
     - Click "Upload" and wait 2-3 minutes
     - **Do NOT remove power during firmware update**
     - Update complete when PWR is solid and SYS blinks slowly at 1 Hz

4. **Configure Robot Radio**
   - Select **Robot Radio Mode**
   - Enter your team number (e.g., 58)
   - Enter suffix (optional - helps identify your robot)
   - Enter 6 GHz WPA/SAE key (password for 6 GHz network)
   - Enter 2.4 GHz WPA/SAE key (password for 2.4 GHz network, if used)
   - Click "Configure" or "Save"

5. **Verify Configuration**
   - Radio will reboot
   - WiFi network should appear: `58` (or your team number with suffix if added)
   - Connect to verify password works

### Network Details

After programming, the radio creates:

- **6 GHz SSID:** `58` (or team number + suffix)
- **2.4 GHz SSID:** `58` (only if 2.4 GHz is enabled via DIP switch 3)
- **roboRIO IP:** `10.0.58.2` (10.TE.AM.2)
- **Driver Station IP:** `10.0.58.5` (10.TE.AM.5)
- **Radio IP:** `10.0.58.1` (10.TE.AM.1)

### Troubleshooting

**Cannot reach http://radio.local/:**
- Disconnect WiFi on laptop (disable all other network connections)
- Download and use [Network Assistant tool](https://frc-radio.vivid-hosting.net/miscellaneous/network-assistant-tool)
- Disable Windows Firewall temporarily
- Ensure FRC Game Tools is installed (provides mDNS responder)
- Try navigating to **http://192.168.69.1/** instead
- Set static IP if needed:
  - IP Address: `192.168.69.2`
  - Subnet Mask: `255.255.255.0`
  - Gateway: Leave blank
  - DNS: `192.168.69.1` or leave blank

**Robot Won't Connect After Programming:**
- Verify team number entered correctly in radio config
- Check Driver Station team number matches radio
- Power cycle the radio
- Re-open web config and verify settings

**Radio Gets Hot:**
- Use heatsink (included with FRC radio kit)
- Ensure proper airflow around radio

### Best Practices

- **Program radio at start of build season** and verify before first practice
- **Use two VH-109 radios** - one on robot, one as access point for best performance
- **Bring spare programmed radio to competition** in case of failure
- **Label your radio** with team number using permanent marker
- **Test connection** before moving robot - verify Driver Station sees robot
- **At competition:** Do NOT manually reconfigure - field computers will handle setup

---

## Where is Code Stored for Each Robot

### Overview
Robot code is stored in two locations: GitHub (source control) and the roboRIO (deployed code).

### GitHub - Team 58 Organization

**Organization URL:** https://github.com/first-team-58

**Why GitHub:**
- Version control - track all code changes
- Collaboration - multiple people can work on code
- Backup - code is never lost
- History - can revert to previous versions

**Typical Repository Structure:**
- Each robot has its own repository named `year-game`
- Examples: `2025-Reefscape`, `2024-Crescendo`, `2023-ChargedUp`
- Code is in the `main` or `develop` branch
- Feature branches for new development
- **Event branches** for each competition: `Week1-GraniteState`, `Week3-PineTree`, `Worlds`, etc.
  - Maintains stable code snapshot from each event
  - Allows rollback if issues arise at later competitions

**Cloning a Repository:**
```bash
git clone https://github.com/first-team-58/2025-Reefscape.git
```

### On Your Computer

**After cloning, code lives locally:**
- Example: `C:\Users\Student\Repos\team58\2025-Reefscape\`
- Edit code in VS Code
- Changes stay local until you commit and push to GitHub

**Key Directories:**
```
robot-project/
├── src/main/java/frc/robot/     # Java source code
├── src/main/deploy/             # PathPlanner paths, configs
├── vendordeps/                  # Third-party libraries
└── build.gradle                 # Build configuration
```

### On the roboRIO

**Deployed Code Location:**
```
/home/lvuser/
```

**What's Stored:**
- `FRCUserProgram.jar` - Compiled robot code
- `deploy/` - Files from `src/main/deploy/`
- Logs (if no USB drive plugged in)

**Accessing roboRIO Files:**
- **USB:** SFTP to `172.22.11.2` (username: `lvuser`, password: blank)
- **WiFi:** SFTP to `10.0.58.2` or `roboRIO-58-FRC.local`
- **Web:** http://roboRIO-58-FRC.local/ (read-only diagnostics)

### AdvantageKit Logs

**USB Drive (Recommended):**
- Plug USB into roboRIO
- Logs save to `/media/sda1/`
- Remove USB and view `.wpilog` files in AdvantageScope

**roboRIO Storage (Backup):**
- If no USB: logs save to `/home/lvuser/logs/`
- Limited space - old logs deleted automatically

### Key Takeaways

✅ **Source code on GitHub** - https://github.com/first-team-58  
✅ **Clone to your computer** - Edit in `src/main/java/frc/robot/`  
✅ **Deploy to roboRIO** - Code runs from `/home/lvuser/`  
✅ **Always use USB for logs** - Plug into roboRIO for AdvantageKit  

---

## How is Code Deployed

### Overview
Deploying code compiles your Java source into executable format and transfers it to the roboRIO. This is called "cross-compilation" because code is compiled on your computer for the roboRIO's architecture.

### Prerequisites
- Robot powered on (roboRIO booted)
- Computer connected to robot network (WiFi or USB)
- Driver Station shows robot communication

### Deployment Methods

**Three ways to deploy from VS Code:**

1. **Command Palette:**
   - Press `Ctrl+Shift+P` (Windows) or `Cmd+Shift+P` (Mac)
   - Type "Deploy Robot Code"
   - Press Enter

2. **VS Code Menu:**
   - Click the `...` (ellipses) in top-right corner
   - Select "Deploy Robot Code"

3. **Right-click build.gradle:**
   - Right-click `build.gradle` in file explorer
   - Select "Deploy Robot Code"

### What Happens During Deployment

1. **Compile Code:**
   - Gradle builds Java source files
   - Creates `FRCUserProgram.jar`
   - Packages dependencies

2. **Transfer Files:**
   - Uploads JAR to `/home/lvuser/` on roboRIO
   - Copies `src/main/deploy/` contents to roboRIO
   - Updates libraries if needed

3. **Restart Robot Code:**
   - Stops currently running program
   - Starts new program
   - RioLog opens showing console output

### Connection Types

**WiFi Deployment:**
- Connect to robot network (SSID: `58`)
- roboRIO IP: `10.0.58.2`
- Slower than USB, but convenient

**USB Deployment:**
- Connect USB cable from computer to roboRIO
- roboRIO IP: `172.22.11.2`
- Faster and more reliable
- **Best for competitions** - no radio needed

### Successful Deployment

Look for:
- **"Build Successful"** message in VS Code
- **RioLog window opens** automatically
- **Console output** from robot code
- **Green "Robot Code" indicator** in Driver Station

### Troubleshooting

**Cannot find roboRIO:**
- Verify robot is powered on
- Check network connection (WiFi or USB)
- Ping `10.0.58.2` (WiFi) or `172.22.11.2` (USB)
- Check Windows Firewall settings

**Build fails:**
- Check for code syntax errors
- Verify all imports are correct
- Clean and rebuild: Command Palette → "Clean Robot Code"
- Check Gradle output for specific errors

**Deployment interrupted:**
- **Never power off during deployment** - can corrupt roboRIO
- If corrupted, may need to re-image roboRIO
- Let deployment complete fully before power cycling

**Code deploys but won't run:**
- Check Driver Station console for errors
- Verify robot code indicator is green
- Look for exceptions in RioLog output
- Check for missing dependencies

### Best Practices

- **Use USB at competitions** - faster and doesn't require radio
- **Always check RioLog** - verify code starts without errors
- **Test after every deploy** - don't assume it worked
- **Let deployment finish** - wait for "Build Successful" message
- **Keep laptop plugged in** - deployment can drain battery quickly

### Key Takeaways

✅ **Deploy via Command Palette** - `Ctrl+Shift+P` → "Deploy Robot Code"  
✅ **USB is faster** - Use at competitions for quick turnaround  
✅ **Never interrupt deployment** - Can corrupt roboRIO filesystem  
✅ **Check RioLog** - Confirms code is running without errors  
✅ **Green indicator = success** - Look for green "Robot Code" in Driver Station  

---

## AdvantageKit Advanced Logging

### Overview
**AdvantageKit** is an advanced logging framework developed by Team 6328 that Team 58 uses for all robot code. It enables **log replay** - the ability to replay the full state of robot code in simulation from a log file, making debugging significantly more powerful than standard logging.

**Documentation:** https://docs.advantagekit.org/  
**GitHub:** https://github.com/Mechanical-Advantage/AdvantageKit

### Why Team 58 Uses AdvantageKit

**Key Benefits:**
- **Log Replay** - Rerun robot code in simulation using logged data
- **Deterministic Replay** - Exact reproduction of robot behavior from logs
- **Post-Match Analysis** - Debug issues without having robot present
- **Code Validation** - Test code changes against historical logs
- **Better Debugging** - See exact state of all inputs/outputs at any moment

**Team 58 Template:**
- All 2026 robot code starts from AdvantageKit template project
- Provides pre-configured logging for common subsystems
- Includes IO layer pattern for hardware abstraction

### How AdvantageKit Works

**IO Layer Pattern:**
```java
// Interface defines what gets logged
public interface GyroIO {
  @AutoLog
  public static class GyroIOInputs {
    public double yawDeg = 0.0;
    public double pitchDeg = 0.0;
  }
  
  public default void updateInputs(GyroIOInputs inputs) {}
}

// Real hardware implementation
public class GyroIOPigeon2 implements GyroIO {
  public void updateInputs(GyroIOInputs inputs) {
    inputs.yawDeg = pigeon.getYaw().getValue();
    inputs.pitchDeg = pigeon.getPitch().getValue();
  }
}

// Simulation implementation
public class GyroIOSim implements GyroIO {
  // Uses logged values during replay
}
```

**What Gets Logged:**
- All sensor inputs (gyro, encoders, vision, etc.)
- All motor outputs (voltages, velocities, positions)
- Driver inputs from Driver Station
- Robot state (enabled, disabled, mode)
- Custom telemetry values

### Using AdvantageScope

**AdvantageScope** is the companion app for viewing AdvantageKit logs.

**Download:** https://github.com/Mechanical-Advantage/AdvantageScope

**Key Features:**
- Timeline view of all logged values
- Graph multiple values simultaneously
- 3D field visualization with odometry
- Correlate `.wpilog` (robot) with `.dslog` (Driver Station)
- Export data to CSV for analysis
- Video sync with match footage

**Opening Logs:**
1. Remove USB drive from roboRIO
2. Plug USB into computer
3. Open AdvantageScope
4. File → Open → Select `.wpilog` file
5. Optionally add corresponding `.dslog` file

**Common Views:**
- **Line Graph** - Battery voltage, motor currents, sensor values over time
- **3D Field** - Robot position and pose history
- **Odometry** - Visualize swerve module states
- **Console** - View logged print statements

### Log Replay Workflow

**1. Capture Log on Robot:**
- Robot runs normally with USB drive plugged in
- AdvantageKit logs all inputs to `.wpilog` file

**2. Replay in Simulation:**
- Open log file in robot code
- Robot code runs in simulation using logged inputs
- Code executes identically to real robot run

**3. Test Code Changes:**
- Modify robot code
- Replay same log file
- Compare outputs to verify fix works

**4. Validate:**
- Confirm code changes produce expected results
- Deploy updated code to robot

### Best Practices

**During Practice:**
- **Always use USB drive** - Plug into roboRIO before powering on
- **Label USB drives** - Write team number and "Robot Logs"
- **Check log file size** - Should grow during operation
- **Review in AdvantageScope** - Verify logging is working

**At Competitions:**
- **Fresh USB each day** - Start with empty drive
- **Backup logs immediately** - Copy to laptop after each match
- **Organize by match** - Rename logs with match number (e.g., `QM15.wpilog`)
- **Share with mentors** - Send logs if asking for help

**For Debugging:**
- **Open log in AdvantageScope** - Visualize what happened
- **Identify exact timestamp** - When issue occurred
- **Check all inputs** - Were sensors reading correctly?
- **Replay in simulation** - Reproduce the issue
- **Fix and validate** - Test fix against same log

### Troubleshooting

**No logs on USB drive:**
- Verify USB is formatted as FAT32
- Check roboRIO recognizes USB (look in `/media/sda1/`)
- Ensure AdvantageKit is initialized in robot code
- Check for errors in RioLog

**Log replay doesn't work:**
- Verify using correct IO implementations (sim vs real)
- Check that `@AutoLog` annotations are present
- Ensure `Logger.processInputs()` is called in `periodic()`
- Look for exceptions in simulation console

**AdvantageScope won't open log:**
- Update AdvantageScope to latest version
- Verify log file isn't corrupted (check file size > 0)
- Try opening log on different computer
- Check AdvantageScope console for error messages

### Key Takeaways

✅ **Team 58 uses AdvantageKit template** - All 2026 robots start here  
✅ **Log replay is powerful** - Debug without robot present  
✅ **Always use USB drive** - Logs save to `/media/sda1/` automatically  
✅ **AdvantageScope is essential** - Learn to use graphs, 3D field, and timeline  
✅ **IO layer pattern** - Separates hardware from logic for replay capability  

---

**Training Complete!** You now have the essential knowledge to work with Team 58's FRC robot programming workflow.


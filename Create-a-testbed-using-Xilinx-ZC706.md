# [General Info]
1. FPGA HW: Xilinx Zynq-7000 SoC ZC706 Evaluation Kit
2. OS: Ubuntu 18.04.4 LTS (Bionic Beaver)
3. SW Package: Xilinx Vivado 2019.1
4. SDK: Vivado SDK
5. Main Reference: [UG1165 - Zynq-7000 SoC: Embedded Design Tutorial](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_2/ug1165-zynq-embedded-design-tutorial.pdf) (v2019.1)

# [Installation]
1. Install OS (Can use VirtualBox): Required 100~200 GBytes
2. Install SW on the OS (Download it from Xilinx Webpage)
3. Add a License (A serial key is included in the product box)
4. Reference: [UG973 - Vivado Design Suite User Guide: Release Notes, Installation, and Licensing](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_2/ug973-vivado-release-notes-install-license.pdf) (v2019.2)

# [Design HW]
### 1. Download [Code]
### 2. Execute Vivado 2019.1
### 3. Execute create_project.tcl file in Tcl Console (Located bottom left in Vivado)
  1. Type: cd [directory where the downloaded file located] (use 1micro_blaze directory)
  2. Type [source create_project.tcl]
  3. Click: Flow Navigator – IP INTEGRATOR – Open Block Design
  4. Check the result
  - Diagram: ZYNQ, MicroBlaze, Memories, Connectors, etc.
  - Address Editor: microblaze_0, processing_system7_0
### 4. Generate Bitstream
  1. Click: Flow Navigator – PROGRAM AND DEBUG – Generate Bitstream
  2. Click [yes] if popup window
  3. Click [OK] with [Launch runs in local host] option in [Launch Runs] window
  - Vivado will automatically do [Run Simulation], [Run Synthesis], [Run Implementaion] to generate bitsream and it takes time (3~30 minutes)
  - A created Bitstream file is used to program ZC706 in SDK

# [Export HW design to SDK]
  1. Click: File – Export – Export Hardware … in Vivado
  2. Check [Include Bitstream] option
  3. Click [OK]

# [Design SW]
### 1. Execute SDK
1. Click: File - Launch SDK in Vivado
2. Click [OK]
3. SDK will open with HW design including the bitstream
### 2. Import source files
1. Download source files
2. Create [ProcessingSystem]
* Click: File – New – Application Project
* Project Name: ProcessingSystem
* OS Platform: standalone
* Hardware Platform: design_1_wrapper_hw_platform_0
* Processor: ps7_coretexa9_0
* Language: C
* Board Support Package: Create New
* Click [Next]
* Select [Hello World]
* Click [Finish]
3. Create [MicroBlaze]
* Click: File – New – Application Project
* Project Name: Micro Blaze (User choice)
* OS Platform: standalone
* Hardware Platform: design_1_wrapper_hw_platform_0
* Processor: microblaze_0
* Language: C
* Board Support Package: Create New
* Click [Next]
* Select [Hello World]
* Click [Finish]
4. Copy the downloaded source codes
* ProcessingSystem: Project Explorer – ProcessingSystem – src – helloworld.c
* MicroBlaze: Project Explorer – MicroBlaze – src – helloworld.c
* Note: The SDK follows C language here. You may need more things like [import files] if you want more functions
### 3. You can modify the source codes if you want to do something different

# [Program/Run FPGA (ZC706)]
### 1. Execute SDK if it’s not open
### 2. Set Configurations
1.      Click: Run – Run Configurations
2.      Right Click [Xilinx C/C++ application (System Debugger)]
3.      Click [New]
4.      [Target Setup] Tab
* Debug Type: Standalone Application Debug
* Connection: Local
* Check Options: [Program FPGA], [Run ps7_init], [Run ps7_post_config]
5.      [Application] Tab
* Check [Stop at ‘main’]
* Check Processor: [microblaze_0], [ps7_coretexa9_0]
* Check [Reset processor]
6.      Click [Apply], [Close]
### 3. Connect Cables: UART, JATAG
1.      Set ZC706 switches
* SW4: 0-1 (off-on)
* SW11: 0-0-0-0-0 (all down)
### 4. Run [screen] to see the result using UART
1.      Open Ubuntu Terminal
2.      Type [dmesg | grep ttyUSB0]
* Result: [ 1258.264841] usb 1-2: cp210x converter now attached to ttyUSB0
* If ttyUSB0 is disconnected, check the cable connection, turn on the ZC706, or reboot the PC, and type the command again
3.      Type [screen /dev/ttyUSB0 115200]
* Result: Terminal screen changes
* If show up [screen is terminating], reboot the PC or google it and try again
### 5. Run Project
1.      Execute SDK if it’s not open
2.      Click: Run – Run Configurations
3.      Click [System Debugger …] under [Xilinx C/C++ application (System Debugger)]
4.      Check if the Configurations not changed
* If changed, Set them to the original
5.      Click [Run]
* It takes time to complete launching
* You can see standard output/error in the Terminal using ‘screen’ when it’s running

# [Run Peta-Linux on ZC706]
### 1. Turn off ZC706
### 2. Download Peta-Linux to a SD cared
### 3. Put the SD card to ZC706
### 4. Connect Cables: UART
1.      Set ZC706 switches
* SW4: 0-1 (off-on)
* SW11: 0-0-1-1-0 (off-off-on-on-off)
### 5. Run [screen] to see the result using UART
1.      Open Ubuntu Terminal
2.      Type [dmesg | grep ttyUSB0]
* Result: [ 1258.264841] usb 1-2: cp210x converter now attached to ttyUSB0
* If ttyUSB0 is disconnected, check the cable connection, turn on the ZC706, or reboot the PC, and type the command again
3.      Type [screen /dev/ttyUSB0 115200]
* Result: Terminal screen changes
* If show up [screen is terminating], reboot the PC or google it and try again
### 6. Turn on ZC706
1.      Result: Peta-Linux is booting
* You can see booting process in the Terminal using ‘screen’
2.      ID/PW: root/root

# [Run Peta-Linux and applications together]
### 1. Note
1.      Peta-Linux: Run by the Processing System
2.      Application: Run by the MicroBlaze
3.      It is recommended to run one process for one processing unit
* Ex: ProcessingSystem-PetaLinux, MicroBlaze0-application0, MicroBlaze1-application1, MicroBlaze2-application2 …
4.      It is possible to create multiple MicroBlaze in HW design, but complicated
### 2. Run Peta-Linux
### 3. Run applications
1.      Execute Vivado SDK
2.      Set Configurations (Important)
* [Target Setup] Tab: Check only [Program FPGA]
* [Application] Tab: Check only [Stop at ‘main’] and [microblaze_0, 1, 2 …] / Never touch any other things like processing system
3.      Click [Run]
4.      Result: Peta-Linux and applications run together

# [Useful Info with SDK]
### 1. Read data in processing system’s memory from MicroBlaze
1.      Note: Need to flush cache to read the most recent value
2.      #include <xil_cache.h>
3.      Processing System Code: Xil_DCacheFlush();
4.      MicroBlaze Code: Xil_DCacheInvalidate();

# [Export existing project HW design to Tcl file]
### 1. Type [write_project_tcl create_project.tcl] in Tcl Console (Located bottom left in Vivado)
  1. File name (create_project.tcl) is variable
  2. Ex: write_project_tcl /home/myusername/project/filename.tcl
### 2. Copy the original project file (Need when execute the Tcl file later)
  1. /project/ project.srcs/sources_1/bd/design_1/hdl/design_1_wrapper.vhd
### 3. Modify the [create_project.tcl] file
  1. `-- [file normalize "${origin_dir}/SpacecraftCybersecurityTestbed/testbed_v1/testbed_v1.srcs/sources_1/imports/SpacecraftCybersecurityTestbed/design_1_wrapper.vhd"]\`-> `-- [file normalize "${origin_dir}/design_1_wrapper.vhd"]\`
  2. `-- set file "SpacecraftCybersecurityTestbed/design_1_wrapper.vhd"` -> `-- set file "design_1_wrapper.vhd"`
### 4. Note: Place the [create_project.tcl] and [design_1_wrapper.vhd] in a same directory (Tcl file is sensitive to Path)

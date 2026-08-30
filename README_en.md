# **Adaps Photonics ADS6311 dToF Sensor Linux Driver Porting Guide**
## Linux_Driver_porting_guide_for_ads6311
([Chinese version](README.md))


### Revision History

| Version |    Date     |                                            Description                                            |
| ------ | ---------- | ------------------------------------------------------------------------------------------------ |
| V1.0 | 2026/08/28 | Initial release, based on the ADS6311 v5.1.0 driver<br>Supports the RK3568 (Linux 5.10) and TI Am62a (Linux 6.1) platforms |


### Special Notes

1. The driver is closely coupled with the hardware circuitry. Our driver release package is provided for reference only. Customers should fully understand the driver source code and make the appropriate modifications (including build-switch configuration) according to their actual hardware environment.
2. By default, the driver communicates with the sensor over the SPI interface. To use the I2C interface instead, change the build options.


## 1. Introduction

This document provides a reference driver development solution for the Adaps Photonics ADS6311 dToF sensor and its related modules. The ADS6311 reference design is based on the V4L2 driver framework on SoC Linux platforms. The reference SoC platforms are:

- **Rockchip RK3568** (Linux kernel 5.10.110) — continuously maintained and updated
- **TI Am62a** (Linux kernel 6.1.46) — adapted for an early Alpha customer, not continuously updated

The driver exposes numerous device attributes. After opening a UART/ADB/SSH terminal, you can use a few simple commands to query the driver version, dump registers, check the MCU status, read voltage and temperature information, and even run some unit tests.

The driver also adds the debugfs file `/sys/kernel/debug/adaps/dbg_ctrl`. With simple echo commands you can enable or disable per-module log output, turn on the test pattern output, and access other extra features.

### Key Features of the ADS6311 Driver

- **Dual communication interfaces**: The ADS6311 supports both SPI and I2C to communicate with the dToF sensor; select one via the build switches `SENSOR_COMM_WITH_SPI` / `SENSOR_COMM_WITH_I2C`.
- **MCU controller subsystem**: The MCU that works with the ADS6311 module (e.g., STM32F407, CMA239) controls the VCSEL driver chip, temperature acquisition, Vop voltage control, PVDD power management, and other functions.
   The MCU communicates with the SoC over SPI, I2C, or RPMsg, and its firmware can be upgraded online through the SoC link.
- **Calibration data Flash driver**: The ADS6311 module has a built-in NOR Flash that stores calibration data. The driver supports multiple access methods, including SPI-dev, the MTD driver, and MCU proxying.
- **RAW data**: MIPI CSI-2 output with 2/4 data lanes, up to 1.5 Gbps per lane.
- **Frame synchronization**: Supports the fsync/ssync frame-sync signals; the ADS6311 can operate in master or slave mode.
- **PVDD strong/weak switching strategy**: Supports switching between the strong and weak PVDD voltage levels, combined with dual ROI SRAM register switching, to cover both near- and far-range measurement.
- **PBRS support**: Supports pseudo-random bit sequence (PBRS) seed updates.



## 2. ADS6311 Module Components

The ADS6311 module driver covers the following devices:

|       Device Function       |    Interface    |               Remarks                |
| ------------------------- | ------------- | --------------------------------- |
| ADS6311 dToF sensor | SPI/I2C       | Primary device, built into the module                   |
| Companion MCU controller (MCU board) | SPI/I2C/RPMsg | External to the module; handles voltage, temperature, and VCSEL control |
| Calibration data NOR Flash   | SPI           | Built into the module; stores calibration data              |
| VCSEL driver        | MCU-controlled       | Built into the module                           |

Besides the dToF sensor as the primary device, the MCU controller and the NOR Flash are attached to it as independent driver instances, which makes them easy to manage and control.

The dToF sensor requires a special negative voltage (Vop, in the range of -20 V to -30 V), and the laser TX side requires a special PVDD voltage (in the range of 6 V to 12 V). The Vop voltage must also be adjusted promptly as the internal chip temperature changes (after streaming starts, the driver periodically reads the temperature through the MCU and adjusts the Vop voltage). In the ADS6311 solution, these voltages are supplied by the companion MCU through its control circuitry.


## 3. Hardware and Software Environment of the Reference Design

### 3.1 Rockchip RK3568 Platform

- **Target platform**: Rockchip RK3568 SoC
- **Kernel version**: Linux 5.10.110
- **SDK package**: RK3568-based Linux 5.10 SDK
- **Driver framework**: V4L2 camera driver framework
- **Sensor communication interface**: SPI (default) / I2C
- **MCU communication interface**: SPI / I2C
- **Sensor MIPI configuration**: 2/4 data lanes, up to 1.5 Gbps per lane, continuous/non-continuous clock
- **MIPI RX clock**: Should generally match the sensor MIPI configuration; on the RK3568 it can also be set directly to 750 MHz

### 3.2 TI Am62a Platform

- **Target platform**: TI Am62a SoC
- **Kernel version**: Linux 6.1.46
- **SDK package**: TI Processor SDK Linux
- **Driver framework**: V4L2 camera driver framework
- **Sensor communication interface**: SPI
- **MCU communication interface**: RPMsg
- **MIPI configuration**: 4 data lanes, 1 Gbps per lane, continuous clock


## 4. List of Modified and Added Files

The driver release package contains two directories, adaps_modified and rockchip_original.
The `<rockchip_original>` directory holds the original source files from the RK3568 Linux 5.10 SDK, while `<adaps_modified>` contains the files we have modified or added.
![](vx_images/301304938439898.png)
```
kernel/arch/arm64/boot/dts/rockchip/rk3568-adaps-hawk-i2c-demo.dts    [Added, DTS for the I2C-mode demo board]
kernel/arch/arm64/boot/dts/rockchip/rk3568-evb.dtsi                   [Modified]
kernel/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10-linux.dts    [Modified]
kernel/arch/arm64/configs/rockchip_linux_defconfig                    [Modified]
kernel/arch/arm64/configs/rockchip_linux_hawk_i2c_defconfig           [Added, kernel defconfig for the I2C-mode demo]
kernel/drivers/media/i2c/ads6311_drv/Kconfig                          [Added]
kernel/drivers/media/i2c/ads6311_drv/Makefile                         [Added]
kernel/drivers/media/i2c/ads6311_drv/ads6311.c                        [Added, main driver file]
kernel/drivers/media/i2c/ads6311_drv/ads6311_build_options.h          [Added, build options for SPI mode]
kernel/drivers/media/i2c/ads6311_drv/ads6311_i2c_build_options.h      [Added, build options for I2C mode]
kernel/drivers/media/i2c/ads6311_drv/ads6311_def_roi_sram.h           [Added]
kernel/drivers/media/i2c/ads6311_drv/ads6311_mcuctrl.c                [Added, MCU control driver]
kernel/drivers/media/i2c/ads6311_drv/ads6311_mcuctrl.h                [Added, MCU control header file]
kernel/drivers/media/i2c/ads6311_drv/ads6311_mcuctrl_porting.c        [Added, MCU communication type porting layer]
kernel/drivers/media/i2c/ads6311_drv/ads6311_reg_settings.c           [Added, built-in register settings for the ADS6311 driver]
kernel/drivers/media/i2c/ads6311_drv/ads6311_spi_flash_driver.c       [Added, SPI Flash calibration data driver]
kernel/drivers/media/i2c/Kconfig                                      [Modified]
kernel/drivers/media/i2c/Makefile                                     [Modified]
kernel/drivers/media/platform/rockchip/cif/capture.c                  [Modified, changes required for dToF]
kernel/drivers/media/platform/rockchip/cif/dev.c                      [Modified, adds device attributes to check for frame drops and MIPI errors]
kernel/drivers/media/platform/rockchip/cif/dev.h                      [Modified, adds the adtof_dt_mode field]
kernel/drivers/spi/spi-rockchip.c                                     [Modified, adds power_save pinctrl support]
kernel/include/uapi/linux/adaps_dtof_uapi.h                           [Added, userspace API header file]
kernel/include/uapi/linux/rk-camera-module.h                          [Modified, adds dToF-related fields]
```

#### Key Functions of the Main Source Files

|             File Name             |                           Description                            |
| ----------------------------- | --------------------------------------------------------- |
| `ads6311.c`                   | Main driver file; implements the V4L2 subdev, misc device, sysfs/debugfs, and more |
| `ads6311_build_options.h`     | Build switch configuration for SPI communication mode                                 |
| `ads6311_i2c_build_options.h` | Build switch configuration for I2C communication mode                                 |
| `ads6311_def_roi_sram.h`      | Default ROI SRAM data definitions                                     |
| `ads6311_mcuctrl.c` / `.h`    | MCU controller driver implementation                                          |
| `ads6311_mcuctrl_porting.c`   | Platform porting/adapter layer for the MCU controller                                    |
| `ads6311_reg_settings.c`      | Sensor register configuration sequences                                       |
| `ads6311_spi_flash_driver.c`  | Calibration data NOR Flash driver                                    |
| `adaps_dtof_uapi.h`           | Userspace interface header file (data types, ioctl commands, etc.)                  |

## 5. Porting Steps

### 5.1 Code Integration

A. **Copy the driver files**: Copy the files under the `<adaps_modified>` directory to the corresponding paths in your SDK:
   - Header file: `adaps_dtof_uapi.h` → copy to `include/uapi/linux/`
   - Driver files: copy the `<ads6311_drv>` directory → to `drivers/media/i2c/`
   - SPI driver changes: `spi-rockchip.c` → original location `drivers/spi/` (required on the RK3568 platform only; if your Linux kernel is not 5.10.110, do not copy the file directly — understand our changes first and then port them)
   - CIF driver changes: `capture.c`, `dev.c`, `dev.h` → copy to `drivers/media/platform/rockchip/cif/` (required on the RK3568 platform only; if your Linux kernel is not 5.10.110, do not copy the file directly — understand our changes first and then port them)

B. **Modify the driver Makefile** (`drivers/media/i2c/Makefile`) to add the ADS6311 driver build entry:
```makefile
  # Add at a suitable location
  obj-$(CONFIG_VIDEO_ADS6311)	+= ads6311_drv/
```
   > Because we use the RK3568 SDK internally for multiple projects, this file may also contain changes required by other projects — please ignore them. The ADS6311 project only needs the single line above.

C. **Modify Kconfig** (`drivers/media/i2c/Kconfig`) to add the ADS6311 driver build entry:
```Kconfig
  # Add at a suitable location
  source "drivers/media/i2c/ads6311_drv/Kconfig"
```
   > Because we use the RK3568 SDK internally for multiple projects, this file may also contain changes required by other projects — please ignore them. The ADS6311 project only needs the single line above.

D. **Modify the Linux kernel feature configuration file** (`arch/arm64/configs/rockchip_linux_defconfig`) to add the build options:
   ```
   # Add at the end of the file
   # adaps modification for ADS6311 dToF sensor on adaps rk3568 SoC board
   CONFIG_DP83720_PHY=y
   CONFIG_USB_CONFIGFS_RNDIS=y
   CONFIG_USB_U_ETHER=y
   CONFIG_USB_F_RNDIS=y
   CONFIG_VIDEO_ADS6311=y
   CONFIG_VIDEO_ADS6311_SPI=y        # Use the SPI interface
   # CONFIG_VIDEO_ADS6311_I2C=y     # Enable when using the I2C interface
   CONFIG_BMI270_SPI=m               # Enable if an IMU is used
   ```

   > **Note**: Select either SPI or I2C according to your hardware design.

### 5.2 Build Option Configuration

The ADS6311 driver is configured through the `ads6311_build_options.h` or `ads6311_i2c_build_options.h` header files. The main configuration items are as follows:

#### 5.2.1 Platform Selection
```c
#define SOC_PLATFORM_MODEL      SOC_PLATFORM_RK3568
// Available values: SOC_PLATFORM_RK3568, SOC_PLATFORM_TI_AM62A
```
   > If you are using a different SoC platform, select RK3568 and then adjust the build options according to your actual platform; also remove or replace some of the Rockchip-specific interfaces with those of your actual platform (e.g., the ioctl command handlers in sensor_ioctl())

#### 5.2.2 Frame Synchronization Configuration
```c
// Option 1: The SoC outputs the fsync signal to the ADS6311 in slave mode (for demonstration only)
// #define ENABLE_SOC_OUTPUT_SYNC_SIGNALS_TO_SLAVE_ADS6311

// Option 2: The ADS6311 works as a slave device, with fsync & ssync provided by an external RGB camera or the MCU
// #define ENABLE_EXTERNAL_FSYNC_SIGNAL_TO_SLAVE_ADS6311

// Option 3: The ADS6311 works as the master device (default; simply leave both options above undefined)
```

#### 5.2.3 MIPI Parameter Configuration
```c
#define MIPI_DATATYPE_MODE_DEFAULT_CFG      MIPI_TWO_DT_MODE
#define DEFAULT_MIPI_DATA_LANE_CNT          MIPI_DATA_LANES_4    // 2/4 lane
#define DEFAULT_MIPI_SPEED_PER_LANE         MIPI_SPEED_1G_BPS    // 500M/720M/1G/1.2G/1.5G
#define DEFAULT_MIPI_CLOCK_TYPE             MIPI_CLOCK_CONTINUOUS
#define SOC_MIPI_RX_CLOCK_FREQ              750                  // SoC MIPI RX clock frequency (MHz)
```

> **Important**: The MIPI parameters are closely coupled with the register configuration — keep them consistent. After changing the MIPI speed, verify the corresponding register settings.

#### 5.2.4 RK3568-Specific Configuration
```c
#define ENABLE_MCUCTRL_DRIVER                       // Enable the MCU controller driver
#define MCU_COMM_WITH_SPI                           // MCU communication: SPI/I2C/RPMsg
#define ENABLE_MCU_RESET_FROM_SOC                   // SoC controls the MCU reset
#define MCU_FIRMWARE_UPGRADE_ENABLE                 // Enable MCU firmware upgrade
#define ENABLE_NOR_FLASH_4_CALIBRATE_DATA           // Store calibration data in NOR Flash
#define SPI_DEV_DRIVER_4_CALIB_FLASH                // Access the Flash via the SPI device driver
#define SENSOR_COMM_WITH_SPI                        // Sensor communication: SPI/I2C
#define SENSOR_XCLK_FROM_SOC                        // SoC provides the sensor clock
#define ENABLE_SENSOR_RESET_FROM_SOC                // SoC controls the sensor reset
```

#### 5.2.5 TI Am62a-Specific Configuration
```c
#define ENABLE_MCUCTRL_DRIVER
#define MCU_COMM_WITH_RPMSG                         // TI platform: communicate with the MCU over RPMsg
#define ENABLE_NOR_FLASH_4_CALIBRATE_DATA
#define MTD_DRIVER_4_CALIB_FLASH                    // Access the Flash via the MTD driver
#define SENSOR_COMM_WITH_SPI
#define ENABLE_SOC_PWM_4_VOP_VOLTAGE                // Control the voltage via SoC PWM
#define ENABLE_NEWKERNEL_MULTIPLE_STREAM_SUPPORT    // Multiple-stream support for kernel 6.3+
```

#### 5.2.6 MCU Controller Configuration

```c
#define ENABLE_MCUCTRL_DRIVER

#if defined(CONFIG_ROCKCHIP_AMP)
    #define MCU_COMM_WITH_RPMSG              // Use RPMsg in RK3568 AMP mode
#else
    // SPI mode:
    #define MCU_COMM_WITH_SPI                // or MCU_COMM_WITH_I2C / MCU_COMM_WITH_RPMSG
    #define ENABLE_MCU_RESET_FROM_SOC
    #define MCU_FIRMWARE_UPGRADE_ENABLE
    #define ENABLE_MCUCTRL_SPI_READBACK_VERIFY

    // I2C mode:
    // #define MCU_COMM_WITH_I2C
    // #define MCU_FIRMWARE_UPGRADE_ENABLE
#endif
#define ENABLE_MCUCTRL_ERROR_INTERRUPT       // Enabled in SPI mode, commented out in I2C mode
```
#### 5.2.7 Calibration Flash Configuration

```c
#define ENABLE_NOR_FLASH_4_CALIBRATE_DATA
#if defined(ENABLE_NOR_FLASH_4_CALIBRATE_DATA)
    #define SPI_DEV_DRIVER_4_CALIB_FLASH     // or MTD_DRIVER_4_CALIB_FLASH
    #define CALIB_FLASH_POWER_CTRL_BY_MCUCTRL
#endif
```
   > On the latest ADS6311 modules, the NOR Flash chip that stores calibration data is read and written by the companion MCU, so the CALIB_FLASH_POWER_CTRL_BY_MCUCTRL build switch must be enabled.
On earlier modules, the NOR Flash chip that stores calibration data is read and written by the SoC Linux system, in which case the SPI_DEV_DRIVER_4_CALIB_FLASH or MTD_DRIVER_4_CALIB_FLASH switch must be enabled instead.

### 5.3 Device Tree (DTS) Configuration

You need to add SPI/I2C device nodes to the device tree and connect them to the MIPI D-PHY device node, and change the node downstream of the D-PHY so that it outputs raw data instead of feeding the ISP module.

Reference device tree files:
- `rk3568-adaps-hawk-i2c-demo.dts` - I2C interface example
- `rk3568-evb1-ddr4-v10-linux.dts` - SPI interface configuration example

Main configuration items:
1. SPI/I2C controller node configuration (clock frequency, chip select, pins, etc.)
2. ADS6311 sensor child node (reg address, clocks, reset-gpios, pinctrl, etc.)
3. MIPI CSI-2 D-PHY configuration (lane count, data types, link-freq, etc.)
4. CIF video capture node configuration

**I2C mode** (see `rk3568-adaps-hawk-i2c-demo.dts`):

Add the sensor and MCU controller nodes on the `i2c4` bus:

```dts
&i2c4 {
    status = "okay";
    clock-frequency = <1000000>;
    assigned-clocks = <&cru CLK_I2C4>;
    assigned-clock-rates = <100000000>;

    ads6311: ads6311@4a {
        reg = <0x4a>;
        status = "okay";
        compatible = "adaps,ads6311";
        power-domains = <&power RK3568_PD_VI>;
        interrupt-parent = <&gpio4>;
        interrupts = <RK_PB1 IRQ_TYPE_LEVEL_HIGH>,
                     <RK_PB6 IRQ_TYPE_EDGE_FALLING>,
                     <RK_PB7 IRQ_TYPE_EDGE_FALLING>;
        reset-gpios = <&gpio4 RK_PB4 GPIO_ACTIVE_LOW>;
        fsync-gpios = <&gpio4 RK_PB6 GPIO_ACTIVE_HIGH>;
        rockchip,camera-module-index = <0>;
        rockchip,camera-module-facing = "back";
        rockchip,camera-module-name = "ADS-63111-TOF";
        rockchip,camera-module-lens-name = "Unknown";
        port {
            ads6311_out: endpoint {
                remote-endpoint = <&mipi_in_ucam0>;
                data-lanes = <1 2>;
            };
        };
    };

    mcuctrl_i2c: mcuctrl_i2c@48 {
        reg = <0x48>;
        status = "okay";
        compatible = "adaps,mcuctrl_i2c";
    };
};
```

**SPI mode** (see the changes in `rk3568-evb1-ddr4-v10-linux.dts`):

Add the sensor node on the `spi3` bus, the MCU controller node on the `spi0` bus, and the calibration Flash node on the `spi2` bus:

```dts
&spi3 {
    status = "okay";
    ads6311_spi: ads6311_spi@0 {
        compatible = "adaps,ads6311spi";
        reg = <0>;
        spi-max-frequency = <15000000>;
        clocks = <&cru CLK_CAM0_OUT>, <&pmucru CLK_WIFI>;
        clock-names = "xvclk", "refclk";
        power-domains = <&power RK3568_PD_VI>;
        interrupt-parent = <&gpio4>;
        interrupts = <RK_PB1 IRQ_TYPE_LEVEL_HIGH>,
                     <RK_PB6 IRQ_TYPE_EDGE_FALLING>,
                     <RK_PB7 IRQ_TYPE_EDGE_FALLING>;
        reset-gpios = <&gpio4 RK_PB4 GPIO_ACTIVE_LOW>;
        commtype-gpios = <&gpio4 RK_PB5 GPIO_ACTIVE_HIGH>;
        fsync-gpios = <&gpio4 RK_PB6 GPIO_ACTIVE_HIGH>;
        ssync-gpios = <&gpio4 RK_PB7 GPIO_ACTIVE_HIGH>;
        rockchip,camera-module-name = "ADS-63111-TOF";
        port {
            ads6311_spi_out: endpoint {
                remote-endpoint = <&mipi_in_ucam0>;
                data-lanes = <1 2 3 4>;
            };
        };
    };
};

&spi0 {
    status = "okay";
    mcu_ctrl@0 {
        compatible = "adaps,mcuctrl";
        reg = <0>;
        spi-max-frequency = <5000000>;
        interrupt-parent = <&gpio0>;
        interrupts = <RK_PC7 IRQ_TYPE_EDGE_RISING>;
        mcurst-gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_LOW>;
        status = "okay";
    };
};

&spi2 {
    status = "okay";
    calib_flash@0 {
        compatible = "adaps,calib_flash";
        reg = <0>;
        spi-max-frequency = <10000000>;
        status = "okay";
    };
};
```
ADS6311 MIPI data link configuration (sensor → dphy → csi2 → rkcif):

```
ADS6311 → CSI2_DPHY0 → MIPI_CSI2 → RKCIF (VICAP)
```

In the DTS, make sure the status of the `csi2_dphy0`, `mipi_csi2`, `rkcif`, `rkcif_mipi_lvds`, `rkcif_mmu` nodes is set to `"okay"` and that the endpoints are wired correctly.

```dts
&csi2_dphy0 {
	status = "okay";

	ports {
		#address-cells = <1>;
		#size-cells = <0>;
		port@0 {
			reg = <0>;
			#address-cells = <1>;
			#size-cells = <0>;

			mipi_in_ucam0: endpoint@1 {
				reg = <1>;
//i2c				remote-endpoint = <&ads6311_out>;
				remote-endpoint = <&ads6311_spi_out>;
				data-lanes = <1 2 3 4>;
			};
			mipi_in_ucam1: endpoint@2 {
				reg = <2>;
				remote-endpoint = <&gc8034_out>;
				data-lanes = <1 2 3 4>;
			};
			mipi_in_ucam2: endpoint@3 {
				reg = <3>;
				remote-endpoint = <&ov5695_out>;
				data-lanes = <1 2>;
			};
		};
		port@1 {
			reg = <1>;
			#address-cells = <1>;
			#size-cells = <0>;

			csidphy_out: endpoint@0 {
				reg = <0>;
				remote-endpoint = <&mipi_csi2_input>;
			};
		};
	};
};


/*add by Adaps to support vicap start*/
&mipi_csi2 {
	status = "okay";

	ports {
		#address-cells = <1>;
		#size-cells = <0>;

		port@0 {
			reg = <0>;
			#address-cells = <1>;
			#size-cells = <0>;

			mipi_csi2_input: endpoint@1 {
				reg = <1>;
				remote-endpoint = <&csidphy_out>;
				data-lanes = <1 2 3 4>;
			};
		};

		port@1 {
			reg = <1>;
			#address-cells = <1>;
			#size-cells = <0>;

			mipi_csi2_output: endpoint@0 {
				reg = <0>;
				remote-endpoint = <&cif_mipi_in>;
				data-lanes = <1 2 3 4>;
			};
		};
	};
}


&rkcif {
	status = "okay";
};

&rkcif_mipi_lvds {
	status = "okay";

	port {
		cif_mipi_in: endpoint {
			remote-endpoint = <&mipi_csi2_output>;
			data-lanes = <1 2 3 4>;
		};
	};
}

&rkcif_mmu {
	status = "okay";
};
```

   > For the Linux V4L2 topology graph, see the illustrations in Section 6.x


### 5.4 Building and Deployment

1. Typical kernel build steps:
**SPI mode:**
```bash
make ARCH=arm64 rockchip_linux_defconfig
make ARCH=arm64 -j8
```

**I2C mode:**
```bash
make ARCH=arm64 rockchip_linux_hawk_i2c_defconfig
make ARCH=arm64 -j8
```

2. The Rockchip platform applies some Android-like customizations to the kernel and supports ADB; the kernel is flashed using the boot.img image. See the official Rockchip documentation for the detailed procedure. Customers should adapt this to the platform they actually use.

3. Deploy the generated kernel image and driver modules (if built as modules) to the board and reboot for the changes to take effect.


## 6. Driver Verification

### 6.1 Viewing and Checking the Linux V4L2 Topology Graph
After the target Linux system has finished booting, run the following media-ctl command to print the dot graph text, then copy & paste the output into the left pane of https://dreampuf.github.io/GraphvizOnline/ to render the topology graph
```
media-ctl --print-dot -d /dev/media0
```
![](vx_images/569472497294418.png)

![](vx_images/553423081040177.png)
   > In the topology graph on the right, the node containing ads6311 at the top is our dToF sensor, and the /dev/videoX node at the bottom is the CIF node, not the ISP node of a regular RGB camera. The screenshot below shows the topology graph of a regular RGB camera for comparison
   
![](vx_images/47135468867570.png)

### 6.2 Basic Loading Verification

- Check driver loading: `dmesg | grep DRV_ADS6311` or `dmesg | grep -i adaps`
- Verify the video device node: `ls /dev/video*` (a corresponding video device should exist)
- Verify the misc device node: `ls /dev/ads6311_misc`
- Verify the MCU control device: `ls /sys/class/mcuctrl/` (if MCUCTRL is enabled)

### 6.3 Device Attribute Verification

Verify that our dedicated device attributes exist:
```bash
# Locate the device attribute directory
root@rk356x:~# find /sys -name "info" | grep ads6311
/sys/devices/platform/.../ads6311/info

# View the driver version information
root@rk356x:~# cat /sys/devices/platform/.../ads6311/info
Adaps ads6311 dToF sensor driver
Version:                       5.0.2_LM20260728A
Build Time:                    Fri Jul 30 09:21:30 CST 2026
Communication Interface:       SPI
I2C/SPI Bus Num:               1
I2C/SPI bus frequency:         10000000Hz
I2C address for ads6311:       0xXX
Current TTY:                   pts0
```

### 6.4 Viewing the Build Configuration

```bash
root@rk356x:~# cat /sys/devices/platform/.../ads6311/config
Build switch options:
---------------------------------------------------------
SOC Platform:                            RK3568
Sensor Communication:                    SPI
MCU Controller:                          Yes
MCU Communication:                       SPI
NOR Flash for Calibration:               Yes
MIPI Data Lane Count:                    4
MIPI Speed:                              1000 Mbps
MIPI Clock Type:                         Continuous
SoC MIPI RX Clock Freq:                  750 MHz
Sensor XCLK from SoC:                    Yes
Sensor Reset from SoC:                   Yes
MCU Reset from SoC:                      Yes
MCU Firmware Upgrade:                    Yes
Frame Sync Mode:                         Master
...
```

### 6.5 Viewing the MCU Status

```bash
root@rk356x:~# cat /sys/devices/platform/.../mcuctrl_status
MCU Controller Status:
---------------------------------------------------------
MCU firmware version:                    1.2.3
VCSEL enable:                            Yes
RX work mode:                            FHR
VCSEL channel:                           0
IMU sensor enable:                       No
DV11 voltage:                            1.100 V
SV11 voltage:                            1.100 V
Vop voltage:                             -25.60 V
PVDD voltage:                            9.50 V
Reference voltage:                       1.200 V
PVDD current:                            120.500 mA
RX temperature:                          35.25 degree
TX temperature:                          36.80 degree

Communication statistics:
read fail times:                         0
write fail times:                        0
checksum fail times:                     0
```

### 6.6 Viewing the Sensor Status

```bash
root@rk356x:~# cat /sys/devices/platform/.../ads6311/status
Sensor Status:
---------------------------------------------------------
Power state:                             On
Streaming:                               Yes
Stream time:                             00:05:30
Current frame count:                     9850
Current FPS:                             30.0
Chip temperature:                        36.50 degree
```

### 6.7 Register Read/Write Debugging

```bash
# Read a register (0xAB as an example)
root@rk356x:~# cat /sys/devices/platform/.../ads6311/register
Usage: echo "read <reg_addr>" > register
       echo "write <reg_addr> <value>" > register
       echo "dump" > register

# Read a register
root@rk356x:~# echo "read 0x00" > /sys/devices/platform/.../ads6311/register
root@rk356x:~# dmesg | tail -5
[ads6311] Register 0x00 = 0xXX

# Write a register
root@rk356x:~# echo "write 0xAB 0x01" > /sys/devices/platform/.../ads6311/register
```

### 6.8 Debugfs Debug Control

The driver provides the debugfs file /sys/kernel/debug/adaps/dbg_ctrl:

```bash
# View the current debug control value
root@rk356x:~# cat /sys/kernel/debug/adaps/dbg_ctrl
Current dbg_ctrl: 0x00000000

# Enable the test pattern output (to verify the MIPI path)
root@rk356x:~# echo 0x00000008 > /sys/kernel/debug/adaps/dbg_ctrl

# Dump the registers at stream_on
root@rk356x:~# echo 0x00000002 > /sys/kernel/debug/adaps/dbg_ctrl

# Enable the V4L2 callback logs
root@rk356x:~# echo 0x00000001 > /sys/kernel/debug/adaps/dbg_ctrl

# Disable all debug output
root@rk356x:~# echo 0x00000000 > /sys/kernel/debug/adaps/dbg_ctrl
```


## 7. Chip Power-Up/Power-Down Sequence

The ADS6311 power-up sequence follows the low-voltage-first, high-voltage-last principle, and the power-down sequence is exactly the reverse — high voltage first, low voltage last. Under the Linux V4L2 framework, sensor power-up and power-down are typically implemented in the `s_power()` callback of the `struct v4l2_subdev_core_ops` structure. In our reference driver ads6311.c, these correspond to the three functions `sensor_s_power()`, `sensor_set_power_on()`, `sensor_set_power_off()`.

The actual power control depends on the hardware design of the SoC board:
- Power the sensor through Linux regulators
- Control the power-switching circuitry through GPIOs
- Control all power rails through the MCU (the default for the ADS6311)


## 8. Register Configuration Overview

Under Linux/Android, the configuration of camera-class devices is usually split into several sections:
- Global initialization configuration (the common part)
- Work-mode-related configuration (corresponding to the various resolution settings of an RGB camera)
- stream_on configuration
- stream_off configuration

### 8.1 Configuration Flow

1. **Global initialization configuration**: see `sensor_init_regs` and the related initialization arrays in `ads6311_reg_settings.c`
2. **Write the ROI SRAM registers**: the calibration data is read from the NOR Flash on the module and written into the chip through the ROI SRAM registers
3. **Work mode configuration**:
4. **Configure the streaming-start (streamOn) registers**: see `sensor_streamon_regs`
5. **Streaming-stop (streamOff) registers**: see `sensor_streamoff_regs`

> In addition to the driver's built-in configuration, the driver also supports PC-side software that reads register scripts and sends them down to the target-side driver to write the ADS6311 registers

### 9. MCU Firmware Upgrade

The ADS6311 supports firmware upgrades for the companion MCU. The upgrade procedure is performed through ioctl commands on the /dev/ads6311 device node and mainly consists of: entering the Bootloader → setting the firmware CRC32 and length → transferring the data in blocks → checking the write status → restarting the MCU.

> **Note**: Do not cut power during the firmware upgrade, otherwise the MCU may fail to boot.

### 10. Troubleshooting

1. **Driver probe failure**:
   - Check that the SPI/I2C pin configuration is correct
   - Check that the power and reset pins are working properly
   - Check that the clock frequency is within the range supported by the sensor
   - Check the error logs in dmesg

2. **No RAW data output on MIPI**:
   - Confirm that the MIPI lane configuration matches the hardware
   - Confirm that the MIPI speed configuration matches the SoC RX
   - Try enabling the test pattern to verify the MIPI path
   - Check that the CIF/CSI driver configuration is correct

3. **MCU communication failure**:
   - Check the MCU reset pin level
   - Check the SPI communication speed (5 MHz is recommended)
   - Verify that the MCU firmware is running normally



## 11. Technical Support

To obtain the latest driver source code and relevant documents, please visit the following GitHub
site:
• https://github.com/David1934/Ads6311_Linux_Driver

If you have any questions during porting, please contact our FAE for technical support!
---

**Hangzhou Adaps Photonics Technology Co., Ltd.**
- Website: https://adapsphotonics.com/

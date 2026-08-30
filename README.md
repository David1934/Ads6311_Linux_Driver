# **灵明光子 ADS6311 dToF 传感器 Linux 驱动移植指南**
## Linux_Driver_porting_guide_for_ads6311
([English version](README_en.md))


### 版本历史

| 版本 |    日期     |                                            说明                                            |
| ---- | ---------- | ------------------------------------------------------------------------------------------ |
| V1.0 | 2026/08/28 | 初始版本，基于ADS6311 v5.1.0版本驱动<br>支持 RK3568 (Linux 5.10) 和 TI Am62a (Linux 6.1) 平台 |


### 特别提醒

1. 驱动程序跟硬件电路紧密相关，我们的驱动发布包仅供参考，客户应在充分理解驱动源码后，根据自己实际的硬件环境进行适当的修改（包括一些编译开关的配置）
3. 驱动默认使用 SPI 接口与传感器通信，如需使用 I2C 接口请修改编译选项


## 1. 简介

本文档提供灵明光子 ADS6311 dToF sensor 以及相关模组参考驱动开发方案。ADS6311 参考设计基于 SoC Linux 平台 v4l2 驱动框架。参考 SoC 平台为：

- **Rockchip RK3568** (Linux kernel 5.10.110) -- 持续更新迭代
- **TI Am62a** (Linux kernel 6.1.46) -- 早期为Alpha客户适配过, 未持续更新迭代

驱动中增加了许多的设备属性，在打开 uart/adb/ssh 终端后，通过一些简单的命令即可查询到驱动的版本号、dump 寄存器、查看 MCU 状态、电压温度信息，甚至执行一些单元测试。

驱动中增加 debugfs 的文件 `/sys/kernel/debug/adaps/dbg_ctrl`，使用简单的 echo 命令可以开关基于功能模块的 log 输出，及打开 test pattern 输出等额外的功能支持。

### ADS6311 驱动程序主要特性

- **双通信接口**：ADS6311 同时支持 SPI 和 I2C 两种通信接口与 dToF sensor 通信，通过编译开关 `SENSOR_COMM_WITH_SPI` / `SENSOR_COMM_WITH_I2C` 进行选择。
- **MCU 控制器子系统**：与ADS6311 模组协作的MCU（如 STM32F407、CMA239 等），用于控制 VCSEL driver 芯片、温度采集、Vop 电压控制、PVDD 电源管理等功能。
   MCU 与 SoC 之间可通过 SPI、I2C 或 RPMSG 进行通信, MCU 固件可通过SoC通讯来在线升级.
- **标定数据 Flash 驱动**：ADS6311 模组内置 NOR Flash 用于存储标定数据，驱动支持 SPI-dev、MTD-driver 以及 MCU 代理等多种访问方式。
- **RAW data**：MIPI CSI-2 输出，支持 2/4 data lane，最高 1.5Gbps per lane。
- **帧同步机制**：支持 fsync/ssync 帧同步信号，ADS6311 可工作于 master 或 slave 模式。
- **PVDD 强弱切换策略**：支持 strong/weak 双档 PVDD 电压切换，配合双 ROI SRAM寄存器切换来实现远近距离测量。
- **PBRS 支持**：支持伪随机比特序列（PBRS）种子更新功能。



## 2. ADS6311 模组构成

ADS6311 模组驱动包括以下设备：

|       设备功能       |      接口      |               备注                |
| ------------------- | ------------- | --------------------------------- |
| ADS6311 dToF sensor | SPI/I2C       | 主设备，模组内置                   |
| 协作MCU控制器(MCU板)  | SPI/I2C/RPMsg | 模组外置，负责电压、温度、VCSEL 控制 |
| 标定数据 NOR Flash   | SPI           | 模组内置，存储标定数据              |
| VCSEL driver        | MCU 控制       | 模组内置                           |

除了 dToF sensor 主设备，MCU 控制器和 NOR Flash 使用独立的驱动实例附在主设备上，这样易于管理和控制。

dToF 的工作需要有一个特殊的负压（Vop 电压，范围 -20V ~ -30V），激光发射 TX 端也需要一个特殊的 PVDD 电压（范围 6V ~ 12V），而且 Vop 电压要根据芯片内部温度的变化而及时调整（驱动中在开始出图后会通过 MCU 定时读取温度并调整 vop 电压）。在 ADS6311 方案中，这些电压由协作的MCU 通过控制电路提供。


## 3. 参考设计的硬件软件环境

### 3.1 Rockchip RK3568 平台

- **目标平台**：Rockchip RK3568 SoC
- **内核版本**：Linux 5.10.110
- **SDK 包**：基于 RK3568 的 Linux 5.10 SDK
- **驱动框架**：V4L2 camera 驱动框架
- **传感器通信接口**：SPI（默认）/ I2C
- **MCU 通信接口**：SPI / I2C
- **Sensor MIPI 配置**：2/4 data lane，最高1.5Gbps per lane，连续/非连续时钟
- **MIPI RX 时钟**：一般应与Sensor MIPI 配置匹配, 在Rk3568上直接配置为750 MHz亦可

### 3.2 TI Am62a 平台

- **目标平台**：TI Am62a SoC
- **内核版本**：Linux 6.1.46
- **SDK 包**：TI Processor SDK Linux
- **驱动框架**：V4L2 camera 驱动框架
- **传感器通信接口**：SPI
- **MCU 通信接口**：RPMsg
- **MIPI 配置**：4 data lane，1Gbps per lane，连续时钟


## 4. 修改和新增的文件列表

驱动发布压缩包包含 adaps_modified 和 rockchip_original 两个目录,
其中 `<rockchip_original>` 目录为 RK3568 Linux 5.10 SDK 上原始的源文件，而 `<adaps_modified>` 是我们有修改和新增的文件。
![](vx_images/301304938439898.png)
```
kernel/arch/arm64/boot/dts/rockchip/rk3568-adaps-hawk-i2c-demo.dts    [新增, I2C模式演示板DTS]
kernel/arch/arm64/boot/dts/rockchip/rk3568-evb.dtsi                   [修改]
kernel/arch/arm64/boot/dts/rockchip/rk3568-evb1-ddr4-v10-linux.dts    [修改]
kernel/arch/arm64/configs/rockchip_linux_defconfig                    [修改]
kernel/arch/arm64/configs/rockchip_linux_hawk_i2c_defconfig           [新增, I2C模式演示kernel defconfig]
kernel/drivers/media/i2c/ads6311_drv/Kconfig                          [新增]
kernel/drivers/media/i2c/ads6311_drv/Makefile                         [新增]
kernel/drivers/media/i2c/ads6311_drv/ads6311.c                        [新增, 主驱动文件]
kernel/drivers/media/i2c/ads6311_drv/ads6311_build_options.h          [新增, SPI模式编译选项]
kernel/drivers/media/i2c/ads6311_drv/ads6311_i2c_build_options.h      [新增, I2C模式编译选项]
kernel/drivers/media/i2c/ads6311_drv/ads6311_def_roi_sram.h           [新增]
kernel/drivers/media/i2c/ads6311_drv/ads6311_mcuctrl.c                [新增, MCU控制驱动]
kernel/drivers/media/i2c/ads6311_drv/ads6311_mcuctrl.h                [新增, MCU控制头文件]
kernel/drivers/media/i2c/ads6311_drv/ads6311_mcuctrl_porting.c        [新增, MCU控制通讯类型移植层]
kernel/drivers/media/i2c/ads6311_drv/ads6311_reg_settings.c           [新增, ADS6311驱动内置寄存器设置]
kernel/drivers/media/i2c/ads6311_drv/ads6311_spi_flash_driver.c       [新增, SPI Flash校准数据驱动]
kernel/drivers/media/i2c/Kconfig                                      [修改]
kernel/drivers/media/i2c/Makefile                                     [修改]
kernel/drivers/media/platform/rockchip/cif/capture.c                  [修改, dToF必须的修改]
kernel/drivers/media/platform/rockchip/cif/dev.c                      [修改, 新增一些设备属性, 查看是否丢帧,是否有mipi错误等]
kernel/drivers/media/platform/rockchip/cif/dev.h                      [修改, 新增 adtof_dt_mode字段]
kernel/drivers/spi/spi-rockchip.c                                     [修改, 新增 power_save pinctrl 支持]
kernel/include/uapi/linux/adaps_dtof_uapi.h                           [新增, 用户空间 API接口头文件]
kernel/include/uapi/linux/rk-camera-module.h                          [修改, 新增dToF相关字段]
```

#### 主要源码文件功能要点

|             文件名             |                           说明                            |
| ----------------------------- | --------------------------------------------------------- |
| `ads6311.c`                   | 驱动主文件，实现 V4L2 subdev、misc device、sysfs/debugfs 等 |
| `ads6311_build_options.h`     | SPI 通信模式下的编译开关配置                                 |
| `ads6311_i2c_build_options.h` | I2C 通信模式下的编译开关配置                                 |
| `ads6311_def_roi_sram.h`      | 默认 ROI SRAM 数据定义                                     |
| `ads6311_mcuctrl.c` / `.h`    | MCU 控制器驱动实现                                          |
| `ads6311_mcuctrl_porting.c`   | MCU 控制器平台移植适配层                                    |
| `ads6311_reg_settings.c`      | sensor 寄存器配置序列                                       |
| `ads6311_spi_flash_driver.c`  | 标定数据 NOR Flash 驱动                                    |
| `adaps_dtof_uapi.h`           | 用户空间接口头文件（数据类型、ioctl 命令等）                  |

## 5. 移植步骤

### 5.1 代码集成

A. **复制驱动文件**：将 `<adaps_modified>` 目录下的文件复制到 SDK 对应路径：
   - 头文件：`adaps_dtof_uapi.h` → 复制到 `include/uapi/linux/`
   - 驱动文件：将`<ads6311_drv>`目录 → 复制到 `drivers/media/i2c/`下
   - SPI 驱动修改：`spi-rockchip.c` → 原文件位置 `drivers/spi/`（仅 RK3568 平台需要, 如果您的Linux kernel不是5.10.110, 不能直接拷贝文件, 需要理解我们的修改后进行移植）
   - CIF 驱动修改：`capture.c`、`dev.c`、`dev.h` → 复制到 `drivers/media/platform/rockchip/cif/`（仅 RK3568 平台需要, 如果您的Linux kernel不是5.10.110, 不能直接拷贝文件, 需要理解我们的修改后进行移植）

B. **修改驱动 Makefile**（`drivers/media/i2c/Makefile`），添加 ADS6311 驱动编译项：
```makefile
  # 在合适位置添加
  obj-$(CONFIG_VIDEO_ADS6311)	+= ads6311_drv/
```
   > 由于我司内部使用Rk3568 SDK适配多个项目, 本文件可能还包含一些其他项目所需的修改, 请忽略. ADS6311项目仅需上面这一行修改即可

C. **修改 Kconfig**（`drivers/media/i2c/Kconfig`），添加 ADS6311 驱动编译项：
```Kconfig
  # 在合适位置添加
  source "drivers/media/i2c/ads6311_drv/Kconfig"
```
   > 由于我司内部使用Rk3568 SDK适配多个项目, 本文件可能还包含一些其他项目所需的修改, 请忽略. ADS6311项目仅需上面这一行修改即可

D. **修改 Linux 内核的功能配置选项文件**（`arch/arm64/configs/rockchip_linux_defconfig`），添加编译选项：
   ```
   # 在文件末尾添加
   # adaps modification for ADS6311 dToF sensor on adaps rk3568 SoC board
   CONFIG_DP83720_PHY=y
   CONFIG_USB_CONFIGFS_RNDIS=y
   CONFIG_USB_U_ETHER=y
   CONFIG_USB_F_RNDIS=y
   CONFIG_VIDEO_ADS6311=y
   CONFIG_VIDEO_ADS6311_SPI=y        # 使用 SPI 接口
   # CONFIG_VIDEO_ADS6311_I2C=y     # 使用 I2C 接口时开启
   CONFIG_BMI270_SPI=m               # 如使用 IMU
   ```

   > **注意**：SPI 和 I2C 接口根据硬件设计二选一。

### 5.2 编译选项配置

ADS6311 驱动通过 `ads6311_build_options.h 或 ads6311_i2c_build_options.h 头文件进行功能配置，主要配置项如下：

#### 5.2.1 平台选择
```c
#define SOC_PLATFORM_MODEL      SOC_PLATFORM_RK3568
// 可选值：SOC_PLATFORM_RK3568, SOC_PLATFORM_TI_AM62A
```
   > 如果是其他SoC平台, 可选择RK3568, 然后对编译选项根据实际进行配置, 并对部分Rockchip特有的接口进行删除或替换实际平台的(比如sensor_ioctl()里的几个ioctl命令处理函数)

#### 5.2.2 帧同步配置
```c
// Option 1: SoC 输出 fsync 信号给从模式 ADS6311（仅用于演示）
// #define ENABLE_SOC_OUTPUT_SYNC_SIGNALS_TO_SLAVE_ADS6311

// Option 2: ADS6311 作为从设备，外部 RGB 相机或 MCU 提供 fsync & ssync
// #define ENABLE_EXTERNAL_FSYNC_SIGNAL_TO_SLAVE_ADS6311

// Option 3: ADS6311 作为主设备（默认，不定义上述两个选项即可）
```

#### 5.2.3 MIPI 参数配置
```c
#define MIPI_DATATYPE_MODE_DEFAULT_CFG      MIPI_TWO_DT_MODE
#define DEFAULT_MIPI_DATA_LANE_CNT          MIPI_DATA_LANES_4    // 2/4 lane
#define DEFAULT_MIPI_SPEED_PER_LANE         MIPI_SPEED_1G_BPS    // 500M/720M/1G/1.2G/1.5G
#define DEFAULT_MIPI_CLOCK_TYPE             MIPI_CLOCK_CONTINUOUS
#define SOC_MIPI_RX_CLOCK_FREQ              750                  // SoC MIPI RX 时钟频率(MHz)
```

> **重要提示**：MIPI 参数与寄存器配置高度相关，请保持一致性。修改 MIPI 速度后需要确认对应的寄存器配置。

#### 5.2.4 RK3568 平台特有配置
```c
#define ENABLE_MCUCTRL_DRIVER                       // 启用 MCU 控制器驱动
#define MCU_COMM_WITH_SPI                           // MCU 通信方式：SPI/I2C/RPMsg
#define ENABLE_MCU_RESET_FROM_SOC                   // SoC 控制 MCU 复位
#define MCU_FIRMWARE_UPGRADE_ENABLE                 // 启用 MCU 固件升级
#define ENABLE_NOR_FLASH_4_CALIBRATE_DATA           // 使用 NOR Flash 存储标定数据
#define SPI_DEV_DRIVER_4_CALIB_FLASH                // 使用 SPI 设备驱动访问 Flash
#define SENSOR_COMM_WITH_SPI                        // 传感器通信方式：SPI/I2C
#define SENSOR_XCLK_FROM_SOC                        // SoC 提供传感器时钟
#define ENABLE_SENSOR_RESET_FROM_SOC                // SoC 控制传感器复位
```

#### 5.2.5 TI Am62a 平台特有配置
```c
#define ENABLE_MCUCTRL_DRIVER
#define MCU_COMM_WITH_RPMSG                         // TI 平台使用 RPMsg 与 MCU 通信
#define ENABLE_NOR_FLASH_4_CALIBRATE_DATA
#define MTD_DRIVER_4_CALIB_FLASH                    // 使用 MTD 驱动访问 Flash
#define SENSOR_COMM_WITH_SPI
#define ENABLE_SOC_PWM_4_VOP_VOLTAGE                // 使用 SoC PWM 控制电压
#define ENABLE_NEWKERNEL_MULTIPLE_STREAM_SUPPORT    // 内核 6.3+ 多流支持
```

#### 5.2.6 MCU 控制器配置

```c
#define ENABLE_MCUCTRL_DRIVER

#if defined(CONFIG_ROCKCHIP_AMP)
    #define MCU_COMM_WITH_RPMSG              // RK3568 AMP 模式下使用 RPMSG
#else
    // SPI 模式：
    #define MCU_COMM_WITH_SPI                // 或 MCU_COMM_WITH_I2C / MCU_COMM_WITH_RPMSG
    #define ENABLE_MCU_RESET_FROM_SOC
    #define MCU_FIRMWARE_UPGRADE_ENABLE
    #define ENABLE_MCUCTRL_SPI_READBACK_VERIFY

    // I2C 模式：
    // #define MCU_COMM_WITH_I2C
    // #define MCU_FIRMWARE_UPGRADE_ENABLE
#endif
#define ENABLE_MCUCTRL_ERROR_INTERRUPT       // SPI 模式启用，I2C 模式注释
```
#### 5.2.7 标定 Flash 配置

```c
#define ENABLE_NOR_FLASH_4_CALIBRATE_DATA
#if defined(ENABLE_NOR_FLASH_4_CALIBRATE_DATA)
    #define SPI_DEV_DRIVER_4_CALIB_FLASH     // 或 MTD_DRIVER_4_CALIB_FLASH
    #define CALIB_FLASH_POWER_CTRL_BY_MCUCTRL
#endif
```
   > 最新的ADS6311模组, 存储标定数据的Nor-Flash芯片由协作的MCU来进行读写, 需要打开CALIB_FLASH_POWER_CTRL_BY_MCUCTRL编译开关;
而早期的模组, 存储标定数据的Nor-Flash芯片由SoC Linux系统来读写, 这时需要打开SPI_DEV_DRIVER_4_CALIB_FLASH或MTD_DRIVER_4_CALIB_FLASH开关;

### 5.3 设备树（DTS）配置

需要在设备树中增加 SPI/I2C 设备节点，并将它连接到 MIPI D-PHY 设备节点上，同时修改 D-PHY 的下一级输出节点到 raw data 输出，而不是 ISP 模块。

参考设备树文件：
- `rk3568-adaps-hawk-i2c-demo.dts` - I2C 接口示例
- `rk3568-evb1-ddr4-v10-linux.dts` - SPI 接口配置示例

主要配置内容包括：
1. SPI/I2C 控制器节点配置（时钟频率、片选、引脚等）
2. ADS6311 传感器子节点（reg 地址、clocks、reset-gpios、pinctrl 等）
3. MIPI CSI-2 D-PHY 配置（lane 数、数据类型、link-freq 等）
4. CIF 视频捕获节点配置

**I2C 模式**（参考 `rk3568-adaps-hawk-i2c-demo.dts`）：

在 `i2c4` 总线上添加传感器和 MCU 控制器节点：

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

**SPI 模式**（参考 `rk3568-evb1-ddr4-v10-linux.dts` 的修改）：

在 `spi3` 总线上添加传感器节点，`spi0` 总线上添加 MCU 控制器节点，`spi2` 总线上添加校准 Flash 节点：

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
ADS6311 MIPI 数据链路配置（传感器 → dphy → csi2 → rkcif）：

```
ADS6311 → CSI2_DPHY0 → MIPI_CSI2 → RKCIF (VICAP)
```

DTS 中需要确保 `csi2_dphy0`、`mipi_csi2`、`rkcif`、`rkcif_mipi_lvds`、`rkcif_mmu` 节点的 status 均设置为 `"okay"`，并正确连接 endpoint。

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
};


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
};

&rkcif_mmu {
	status = "okay";
};
```

   > 有关Linux v4l2的topology图, 可参考6.x节的图解


### 5.4 编译与部署

1. 典型的内核编译步骤：
**SPI 模式：**
```bash
make ARCH=arm64 rockchip_linux_defconfig
make ARCH=arm64 -j8
```

**I2C 模式：**
```bash
make ARCH=arm64 rockchip_linux_hawk_i2c_defconfig
make ARCH=arm64 -j8
```

2. Rockchip 平台对内核进行了一些类似 Android 化的定制修改，可支持 adb，kernel 的烧录镜像文件使用 boot.img，具体的步骤参见 Rockchip 官方文档。客户应根据实际使用的平台，进行相应的处理。

3. 生成的内核镜像和驱动模块（若配置为模块）部署到开发板，重启生效。


## 6. 驱动验证

### 6.1 查看与核对Linux v4l2的topology图
在下位机Linux系统启动完毕后, 先用如下media-ctl命令输出dot graph文本，然后将输出文字段copy & paste到https://dreampuf.github.io/GraphvizOnline/ 网站的左侧，会生成拓扑图
```
media-ctl --print-dot -d /dev/media0
```
![](vx_images/569472497294418.png)

![](vx_images/553423081040177.png)
   > 右边的拓扑图中, 顶部的含ads6311字样的节点, 就是我们的dToF sensor, 底部的/dev/videoX是cif节点, 而不是普通rgb camera的isp节点, 下面的截图是普通rgb camera的拓扑图, 可以对比看看差异
   
![](vx_images/47135468867570.png)

### 6.2 基本加载验证

- 检查驱动加载：`dmesg | grep DRV_ADS6311` 或 `dmesg | grep -i adaps`
- 确认视频设备节点：`ls /dev/video*`（应该有对应的 video 设备）
- 确认 misc 设备节点：`ls /dev/ads6311_misc`
- 确认 MCU 控制设备：`ls /sys/class/mcuctrl/`（如启用 MCUCTRL）

### 6.3 设备属性验证

确认我们独有的设备属性是否存在：
```bash
# 查找设备属性目录
root@rk356x:~# find /sys -name "info" | grep ads6311
/sys/devices/platform/.../ads6311/info

# 查看驱动版本信息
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

### 6.4 编译配置查看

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

### 6.5 MCU 状态查看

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

### 6.6 传感器状态查看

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

### 6.7 寄存器读写调试

```bash
# 读取寄存器（0xAB 为例）
root@rk356x:~# cat /sys/devices/platform/.../ads6311/register
Usage: echo "read <reg_addr>" > register
       echo "write <reg_addr> <value>" > register
       echo "dump" > register

# 读寄存器
root@rk356x:~# echo "read 0x00" > /sys/devices/platform/.../ads6311/register
root@rk356x:~# dmesg | tail -5
[ads6311] Register 0x00 = 0xXX

# 写寄存器
root@rk356x:~# echo "write 0xAB 0x01" > /sys/devices/platform/.../ads6311/register
```

### 6.8 Debugfs 调试控制

驱动提供 debugfs 文件 /sys/kernel/debug/adaps/dbg_ctrl：

```bash
# 查看当前调试控制值
root@rk356x:~# cat /sys/kernel/debug/adaps/dbg_ctrl
Current dbg_ctrl: 0x00000000

# 开启 test pattern 输出（用于验证 MIPI 通路）
root@rk356x:~# echo 0x00000008 > /sys/kernel/debug/adaps/dbg_ctrl

# 打开 stream_on 时的寄存器 dump
root@rk356x:~# echo 0x00000002 > /sys/kernel/debug/adaps/dbg_ctrl

# 开启 V4L2 回调 log
root@rk356x:~# echo 0x00000001 > /sys/kernel/debug/adaps/dbg_ctrl

# 关闭所有 debug
root@rk356x:~# echo 0x00000000 > /sys/kernel/debug/adaps/dbg_ctrl
```


## 7. 芯片上下电时序

ADS6311 芯片上电时序遵循先低压后高压的原则，下电时则正好相反，先高压后低压的原则。Linux v4l2 框架下 sensor 的上电和下电通常在 `struct v4l2_subdev_core_ops` 结构体的 `s_power()` 回调函数里来实现，对于我们的参考驱动 ads6311.c，对应 `sensor_s_power()`, `sensor_set_power_on()`, `sensor_set_power_off()` 三个函数。

具体的上下电控制，根据 SoC 板的硬件设计来定：
- 使用 Linux regulator 来供电
- 通过 gpio 口来控制开关硬件电路
- 通过 MCU 来控制各路电源（ADS6311 默认方式）


## 8. 寄存器配置说明

在 Linux/Android 下，camera 类设备的配置，通常分成几段来配置：
- 全局初始化配置（共同部分的配置）
- work mode 相关部分配置（对应 rgb camera 的各种 resolution 配置）
- stream_on 部分配置
- stream_off 部分配置

### 8.1 配置流程

1. **全局初始化配置**：参考 `ads6311_reg_settings.c` 中 `sensor_init_regs` 及相关初始化数组
2. **写 ROI SRAM 寄存器**：标定数据从模组的 NOR Flash 中读取，通过 ROI SRAM 寄存器写入芯片
3. **工作模式配置**：
4. **配置开始出图（streamOn）寄存器**：参考 `sensor_streamon_regs`
5. **停止出图（streamOff）寄存器**：参考 `sensor_streamoff_regs`

> 除了驱动内置配置, 我们的驱动也支持由PC端软件读取寄存器脚本, 然后下发到下位机驱动层去写ADS6311的寄存器

### 9. MCU 固件升级

ADS6311支持对协作的MCU进行固件升级。升级流程通过 /dev/ads6311 设备节点的 ioctl 命令完成，主要包括：进入 Bootloader → 设置固件 CRC32 和长度 → 分块传输数据 → 检查写入状态 → 重启 MCU。

> **注意**：固件升级过程中请勿断电，否则可能导致 MCU 无法启动。

### 10. 常见问题排查

1. **驱动 probe 失败**：
   - 检查 SPI/I2C 引脚配置是否正确
   - 检查电源、复位引脚是否正常
   - 检查时钟频率是否在传感器支持范围内
   - 查看 dmesg 中的错误日志

2. **MIPI没有RAW data输出**：
   - 确认 MIPI lane 配置与硬件一致
   - 确认 MIPI 速度配置与 SoC RX 匹配
   - 尝试开启 test pattern 验证 MIPI 通路
   - 检查 CIF/CSI 驱动配置是否正确

3. **MCU 通信失败**：
   - 检查 MCU 复位引脚电平
   - 检查 SPI 通信速率（建议配置为 5MHz）
   - 确认 MCU 固件是否正常运行



## 11. 技术支持

想获得最新版本的驱动源码及相关文档, 请访问以下 github 站点：
• https://github.com/David1934/Ads6311_Linux_Driver

如果您在移植过程中遇到问题，请联系我司 FAE 寻求技术支持!
---

**杭州灵明光子科技有限公司**
Hangzhou Adaps Photonics Technology Co., Ltd.
- 官网：https://adapsphotonics.com/

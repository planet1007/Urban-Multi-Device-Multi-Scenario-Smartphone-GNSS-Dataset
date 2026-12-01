# Urban Multi-Device Multi-Scenario Smartphone GNSS Dataset

[项目主页](https://github.com/planet1007/Urban-Multi-Device-Multi-Scenario-Smartphone-GNSS-Dataset)

[数据下载](https://www.kaggle.com/datasets/planetwhusgg/urban-multi-scenario-smartphone-gnss-dataset)

## 1. 背景与简介

大众位置服务与智能出行应用对智能手机定位的精度、连续性和稳健性提出了更高要求。2016 年，Android 7.0 开放了全球卫星导航系统（GNSS）原始测量接口。随着手机逐步支持多星座、多频点观测，研究者开始利用伪距、载波相位和多普勒等观测开展定位与测速研究，并探索单点定位（SPP）、实时动态定位（RTK）、精密单点定位（PPP）及 PPP-RTK 等方法。已有试验初步展示了智能手机在良好观测条件下的高精度定位潜力。

然而，在城市车载场景中，观测环境和设备硬件都会影响定位表现。高楼、树木和高架结构会遮挡直达信号，建筑物及周边物体的反射还会引入多路径误差和非视距观测，隧道内则可能出现观测中断。手机天线受尺寸和整机集成空间限制，对弱信号的接收和对多路径的抑制能力有限。不同机型的接收芯片和信号跟踪策略也会影响可用频点、观测噪声和载波相位连续性。这些因素叠加，使手机在复杂路段保持连续、稳定的高精度定位仍面临挑战。 

为研究上述因素在实际行车中的影响，本团队于 2025 年 11 月 11–13 日开展车载试验，在同一辆车上搭载多台 Android 手机，使用 Google 团队开发的 GNSSLogger 软件采集开阔道路、树木遮挡、城市峡谷、高架道路和隧道沿线等场景的 GNSS 原始观测。数据集包含 GNSSLogger 原始日志文件和使用本团队软件转换得到的 RINEX 观测文件，并按序列提供广播星历和后处理参考轨迹。我们希望通过开放这些实测数据，为同行开展城市环境下的手机 GNSS 观测质量分析、跨设备性能比较及定位与测速算法评测提供数据支持。

## 2. 数据采集介绍

### 2.1 车载平台

车载试验在武汉市城市道路开展。如图 1 所示，手机通过支架固定在前挡风玻璃下方的仪表台上，模拟日常车载导航中的手机摆放方式。实验共涉及五款机型，包括 Redmi K40、Redmi K50、Xiaomi Mi 8、vivo X200 Pro mini 和 Google Pixel 9。使用 Google 开发的 GNSSLogger 应用记录原始 GNSS 观测，标称采样间隔为 **1 s**。 [Google GNSSLogger](https://github.com/google/gps-measurement-tools)

<div align="center">
  <img src="https://raw.githubusercontent.com/planet1007/Urban-Multi-Device-Multi-Scenario-Smartphone-GNSS-Dataset/main/fig/device.png" alt="车载采集平台与设备布置" width="400">
</div>

<p align="center"><em>图 1 武汉城市道路车载试验平台与设备布置。</em></p>

### 2.2 参考系统

车辆另搭载 **测量型天线**和 **POMS-GI7683 高精度 GNSS/INS 组合导航系统**。参考位置与速度通过 NovAtel **Inertial Explorer 8.90** 后处理获取。参考文件（`.ref`）使用 WGS84，包含 GPS 周、周内秒、位置、速度、姿态及解算质量字段。 [Inertial Explorer 平滑说明](https://docs.novatel.com/Waypoint/Content/Inertial_Explorer/Smooth_Solutions.htm)

### 2.3 手机型号及其支持系统与频点

实验中的智能手机所支持的系统与频点信息如下表所示。伪距、载波相位和多普勒的实际可用性以转换后的观测值为准。 [Android 星座编号](https://developer.android.com/reference/android/location/GnssStatus) · [频点和 RINEX 观测码](https://files.igs.org/pub/data/format/rinex304.pdf) · [Google Play 设备列表](https://storage.googleapis.com/play_public/supported_devices.html) 

| 测试简称 | 手机型号及日志型号 | Android | GPS | 北斗 | Galileo | GLONASS | QZSS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Mi8-3、Mi8-4 | Xiaomi Mi 8（MI 8 UD、MI 8） | 10 | L1、L5 | B1I | E1、E5a | G1 | L1、L5 |
| K40 | Redmi K40（M2012K10C） | 13 | L1、L5 | B1I、B2a | E1、E5a | G1 | L1、L5 |
| K50 | Redmi K50（22041211AC） | 12 | L1、L5 | B1I、B1C、B2a | E1、E5a | G1 | L1、L5 |
| X200pm | vivo X200 Pro mini（V2419A） | 15 | L1、L5 | B1I、B1C、B2a | E1、E5a、E5b | G1 | L1、L5 |
| Pixel9 | Google Pixel 9 | 14 | L1、L5 | B1I、B1C、B2a | E1、E5a | G1 | L1、L5 |

### 2.4 采集轨迹说明

采集路线涵盖开阔道路、林荫路段、城市峡谷、高架桥下方和隧道等典型场景，可用于比较不同信号接收条件下的手机 GNSS 定位与测速表现。

<div align="center">
  <a href="https://github.com/planet1007/Urban-Multi-Device-Multi-Scenario-Smartphone-GNSS-Dataset/blob/main/fig/%E5%9C%BA%E6%99%AF%E5%9B%BE.pdf">
    <img src="https://raw.githubusercontent.com/planet1007/Urban-Multi-Device-Multi-Scenario-Smartphone-GNSS-Dataset/main/fig/scenes.png" alt="采集路线与典型场景" width="650">
  </a>
  <p><em>图 2 采集路线与典型场景。</em></p>
</div>

本次公开 2025 年 11 月 11–13 日采集的 10 条车载轨迹，覆盖时长合计 11 小时 54 分 32 秒。

每条轨迹的覆盖时长按同一序列各手机 RINEX 文件头记录的共同时间跨度计算。覆盖区间内可能存在观测中断。手机简称对应上表。

| 轨迹序列号 | 覆盖时长 | 测试手机型号 | 路线代称或环境说明 |
| --- | --- | --- | --- |
| 20251111_01 | 00:58:40 | K40、K50、Mi8-3、Mi8-4、X200pm、Pixel9 | 武汉三环 |
| 20251111_02 | 00:59:42 | K40、K50、Mi8-3、Mi8-4、X200pm、Pixel9 | 武汉三环 |
| 20251112_01 | 01:50:49 | K40、K50、Mi8-3、Mi8-4、X200pm、Pixel9 | 武汉二环 |
| 20251112_02 | 01:33:27 | K40、K50、Mi8-3、Mi8-4、X200pm、Pixel9 | 武汉二环 |
| 20251112_03 | 00:52:14 | K40、K50、Mi8-3、Mi8-4、X200pm、Pixel9 | 武大光谷环线 |
| 20251112_04 | 00:31:59 | K40、K50、Mi8-3、Mi8-4、X200pm、Pixel9 | 喻家山北路 |
| 20251113_01 | 01:18:32 | K40、K50、Mi8-3、Mi8-4、X200pm、Pixel9 | 武汉一环 |
| 20251113_02 | 00:26:48 | K40、K50、Mi8-3、Mi8-4、X200pm、Pixel9 | 喻家山北路 |
| 20251113_03 | 01:58:20 | K40、K50、Mi8-3、Mi8-4、X200pm、Pixel9 | 武汉一环 |
| 20251113_04 | 01:24:01 | K40、K50、Mi8-3、Mi8-4、X200pm、Pixel9 | 武大光谷环线 |

## 3. 数据目录说明

`roverDataset/` 按轨迹序列存放流动站数据。同一条轨迹的手机日志、RINEX 观测、参考解和参考轨迹 KML 直接放在该轨迹目录下。广播星历存放在 NaviDataset/，供各轨迹按需选用。以下以 20251111_01 为例展示文件位置。

```text
README.md
README-中文.md
fig/
  device.png
  scenes.png
  场景图.pdf
roverDataset/
  20251111_01/
    ROVE_20251111_01_K40_01.gnsslog
    ROVE_20251111_01_K40_01.25o
    ROVE_20251111_01_K40_01.25o.ref
    ROVE_20251111_01_K50_02.gnsslog
    ROVE_20251111_01_K50_02.25o
    ROVE_20251111_01_K50_02.25o.ref
    ROVE_20251111_01_Mi8-3_03.gnsslog
    ROVE_20251111_01_Mi8-3_03.25o
    ROVE_20251111_01_Mi8-3_03.25o.ref
    ROVE_20251111_01_Mi8-4_04.gnsslog
    ROVE_20251111_01_Mi8-4_04.25o
    ROVE_20251111_01_Mi8-4_04.25o.ref
    ROVE_20251111_01_X200pm_05.gnsslog
    ROVE_20251111_01_X200pm_05.25o
    ROVE_20251111_01_X200pm_05.25o.ref
    ROVE_20251111_01_Pixel9_06.gnsslog
    ROVE_20251111_01_Pixel9_06.25o
    ROVE_20251111_01_Pixel9_06.25o.ref
    20251111_01_reference.kml
NaviDataset/
  brdc3150.25p
  brdc3160.25p
  brdc3170.25p
```

| 数据 | 格式 | 内容与用途 |
| --- | --- | --- |
| 手机原始日志 | .gnsslog | GNSSLogger 记录的接收机时钟、卫星测量时间、载波频率、信号强度、伪距率、累积增量距离和状态等字段。日志也可包含手机惯性数据和定位输出，具体记录类型以文件内容为准。 |
| 手机 RINEX 观测值 | .25o | 从手机日志转换的 RINEX 3.04，按星座和信号存储伪距、载波相位、多普勒和信号强度等观测。 |
| 广播星历 | .25p | 供卫星位置和钟差计算使用的混合星历文件。 |
| 参考真值 | .25o.ref | IE 后处理参考解。评测时按设备、时间和参考位置点匹配。 |
| 参考轨迹 KML | .kml | 每条轨迹由 X200pm 的 .ref 导出一份 KML，供地图浏览。KML 说明中注明来源设备与参考文件。 |

### 3.1 文件名说明

轨迹目录使用 `YYYYMMDD_NN` 命名，前八位表示采集日期，末两位表示当天的采集时段编号。例如，20251111_01 表示 2025 年 11 月 11 日的第 01 个采集时段。

在同一轨迹目录内，同一台手机的日志、RINEX 观测和参考解共用文件名主干 `ROVE_YYYYMMDD_NN_<设备标签>_<设备编号>`。上例中，ROVE_20251111_01_K40_01 对应编号为 01 的 K40，按该主干即可配对 .gnsslog、.25o 和 .25o.ref。用于地图浏览的 KML 按轨迹命名，格式为 `<序列编号>_reference.kml`。

广播星历文件名包含年积日，例如 brdc3150.25p 对应 2025 年第 315 天，即 2025 年 11 月 11 日。

### 3.2 流动站与星历配套表

选定手机的 RINEX 观测文件后，用文件名中的轨迹序列号在下表查找广播星历。同一条轨迹下的各台手机共用对应的星历文件。

| 流动站轨迹序列号 | 广播星历（NaviDataset/） |
| --- | --- |
| 20251111_01 | brdc3150.25p |
| 20251111_02 | brdc3150.25p |
| 20251112_01 | brdc3160.25p |
| 20251112_02 | brdc3160.25p |
| 20251112_03 | brdc3160.25p |
| 20251112_04 | brdc3160.25p |
| 20251113_01 | brdc3170.25p |
| 20251113_02 | brdc3170.25p |
| 20251113_03 | brdc3170.25p |
| 20251113_04 | brdc3170.25p |

## 4. 免责声明

本数据集仅供科研与教学使用。传感器数据及用于生成参考真值的原始观测均在公共区域采集。

## 5. 联系我们

本数据集由武汉大学 **PLANET: Smartphone Positioning Group** 维护。

如有问题与疑问，请联系邮箱: 

刘万科教授：wkliu@sgg.whu.edu.cn; 
林墨丰博士：mofenglin@whu.edu.cn

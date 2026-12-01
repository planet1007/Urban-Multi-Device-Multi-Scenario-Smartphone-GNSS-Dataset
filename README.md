# Urban Multi-Device Multi-Scenario Smartphone GNSS Dataset

[Project homepage](https://github.com/planet1007/Urban-Multi-Device-Multi-Scenario-Smartphone-GNSS-Dataset)

[Data download](https://www.kaggle.com/datasets/planetwhusgg/urban-multi-scenario-smartphone-gnss-dataset)

## 1. Background and Introduction

Location-based services and smart mobility applications require higher accuracy, continuity, and robustness from smartphone positioning. In 2016, Android 7.0 introduced access to raw Global Navigation Satellite System (GNSS) measurements. As smartphones began to support multiple GNSS constellations and frequency bands, researchers started using pseudorange, carrier-phase, and Doppler observations to study positioning and velocity estimation. Methods such as single point positioning (SPP), real-time kinematic (RTK), precise point positioning (PPP), and PPP-RTK have been explored. Existing studies have shown the potential for high-precision smartphone positioning under favorable observation conditions.

In urban vehicle-based applications, both the observation environment and device hardware affect positioning performance. Buildings, trees, and elevated roads can block direct GNSS signals. Reflections from buildings and nearby objects introduce multipath errors and non-line-of-sight (NLOS) reception, while tunnels may cause GNSS outages. Smartphone antennas have limited space within the device, which limits weak-signal reception and multipath suppression. Differences in GNSS chipsets and signal tracking strategies also affect the available frequency bands, observation noise, and carrier-phase continuity. These factors make continuous and stable high-precision positioning challenging on complex urban routes.

To study these effects under real driving conditions, our team conducted vehicle-borne experiments on November 11–13, 2025. Multiple Android smartphones were mounted in the same vehicle. Raw GNSS measurements were collected using GNSSLogger, an application developed by Google, along routes with open roads, tree cover, urban canyons, elevated roads, and tunnels. The dataset provides the original GNSSLogger logs and RINEX observation files converted using software developed by our team. Broadcast ephemerides and post-processed reference trajectories are also provided for each sequence. We share these data to support smartphone GNSS observation quality analysis, comparisons across devices, and the evaluation of positioning and velocity estimation algorithms in urban environments.

## 2. Data Collection

### 2.1 Vehicle Platform

The experiments were conducted on urban roads in Wuhan, China. As shown in Figure 1, the smartphones were mounted on the dashboard below the front windshield to represent typical smartphone placement for in-vehicle navigation. Five smartphone models were used, including the Redmi K40, Redmi K50, Xiaomi Mi 8, vivo X200 Pro mini, and Google Pixel 9. Raw GNSS measurements were recorded using Google's GNSSLogger application at a nominal sampling interval of **1 s**. [Google GNSSLogger](https://github.com/google/gps-measurement-tools)

<div align="center">
  <img src="https://raw.githubusercontent.com/planet1007/Urban-Multi-Device-Multi-Scenario-Smartphone-GNSS-Dataset/main/fig/device.png" alt="Vehicle platform and sensor setup" width="400">
</div>

<p align="center"><em>Figure 1. Vehicle platform and sensor setup for the experiments on urban roads in Wuhan.</em></p>

### 2.2 Reference System

The vehicle was also equipped with a **geodetic GNSS antenna** and a **POMS-GI7683 high-precision GNSS/INS integrated navigation system**. Reference positions and velocities were obtained through post-processing using NovAtel **Inertial Explorer 8.90**. The reference files (`.ref`) use WGS84 and contain the GPS week, GPS time of week, position, velocity, attitude, and solution quality fields. [Inertial Explorer smoothing documentation](https://docs.novatel.com/Waypoint/Content/Inertial_Explorer/Smooth_Solutions.htm)

### 2.3 Smartphone Models and Supported GNSS Signals

The table below lists the GNSS constellations and frequency bands supported by the smartphones used in the experiments. The actual availability of pseudorange, carrier-phase, and Doppler observations should be checked in the converted observation files. [Android constellation identifiers](https://developer.android.com/reference/android/location/GnssStatus), [GNSS signals and RINEX observation codes](https://files.igs.org/pub/data/format/rinex304.pdf), [Google Play device list](https://storage.googleapis.com/play_public/supported_devices.html)

| Device label | Smartphone model and model name in the log | Android | GPS | BDS | Galileo | GLONASS | QZSS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Mi8-3, Mi8-4 | Xiaomi Mi 8 (MI 8 UD, MI 8) | 10 | L1, L5 | B1I | E1, E5a | G1 | L1, L5 |
| K40 | Redmi K40 (M2012K10C) | 13 | L1, L5 | B1I, B2a | E1, E5a | G1 | L1, L5 |
| K50 | Redmi K50 (22041211AC) | 12 | L1, L5 | B1I, B1C, B2a | E1, E5a | G1 | L1, L5 |
| X200pm | vivo X200 Pro mini (V2419A) | 15 | L1, L5 | B1I, B1C, B2a | E1, E5a, E5b | G1 | L1, L5 |
| Pixel9 | Google Pixel 9 | 14 | L1, L5 | B1I, B1C, B2a | E1, E5a | G1 | L1, L5 |

### 2.4 Data Sequences

The routes cover typical environments, including open roads, tree-lined roads, urban canyons, areas beneath overpasses, and tunnels. These sequences can be used to compare smartphone GNSS positioning and velocity estimation performance under different signal reception conditions.

<div align="center">
  <a href="https://github.com/planet1007/Urban-Multi-Device-Multi-Scenario-Smartphone-GNSS-Dataset/blob/main/fig/%E5%9C%BA%E6%99%AF%E5%9B%BE.pdf">
    <img src="https://raw.githubusercontent.com/planet1007/Urban-Multi-Device-Multi-Scenario-Smartphone-GNSS-Dataset/main/fig/scenes.png" alt="Collection routes and typical environments" width="650">
  </a>
  <p><em>Figure 2. Collection routes and typical environments.</em></p>
</div>

This release contains 10 vehicle-borne sequences collected on November 11–13, 2025, with a total common time span of 11 hours, 54 minutes, and 32 seconds.

For each sequence, the common time span is the overlap of the observation periods recorded in the RINEX headers of all test smartphones. Observation gaps may occur within this period. The device labels are defined in the table above.

| Sequence ID | Common time span | Test smartphones | Route or environment |
| --- | --- | --- | --- |
| 20251111_01 | 00:58:40 | K40, K50, Mi8-3, Mi8-4, X200pm, Pixel9 | Wuhan Third Ring Road |
| 20251111_02 | 00:59:42 | K40, K50, Mi8-3, Mi8-4, X200pm, Pixel9 | Wuhan Third Ring Road |
| 20251112_01 | 01:50:49 | K40, K50, Mi8-3, Mi8-4, X200pm, Pixel9 | Wuhan Second Ring Road |
| 20251112_02 | 01:33:27 | K40, K50, Mi8-3, Mi8-4, X200pm, Pixel9 | Wuhan Second Ring Road |
| 20251112_03 | 00:52:14 | K40, K50, Mi8-3, Mi8-4, X200pm, Pixel9 | Wuhan University–Optics Valley loop |
| 20251112_04 | 00:31:59 | K40, K50, Mi8-3, Mi8-4, X200pm, Pixel9 | Yujiashan North Road |
| 20251113_01 | 01:18:32 | K40, K50, Mi8-3, Mi8-4, X200pm, Pixel9 | Wuhan First Ring Road |
| 20251113_02 | 00:26:48 | K40, K50, Mi8-3, Mi8-4, X200pm, Pixel9 | Yujiashan North Road |
| 20251113_03 | 01:58:20 | K40, K50, Mi8-3, Mi8-4, X200pm, Pixel9 | Wuhan First Ring Road |
| 20251113_04 | 01:24:01 | K40, K50, Mi8-3, Mi8-4, X200pm, Pixel9 | Wuhan University–Optics Valley loop |

## 3. Data Directory Structure

The `roverDataset/` directory stores rover data by sequence. Smartphone logs, RINEX observation files, reference solutions, and the reference trajectory KML file are stored directly in each sequence directory. Broadcast ephemerides are stored in `NaviDataset/` for use with the corresponding sequences. The example below shows the file structure for `20251111_01`.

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

| Data | Format | Content and use |
| --- | --- | --- |
| Raw smartphone logs | `.gnsslog` | GNSSLogger records fields such as receiver clock data, satellite measurement times, carrier frequency, signal strength, pseudorange rate, accumulated delta range, and status flags. Logs may also contain smartphone inertial measurements and position outputs. The recorded data types should be checked in each file. |
| Smartphone RINEX observations | `.25o` | RINEX 3.04 files converted from smartphone logs. Observations include pseudorange, carrier phase, Doppler, and signal strength, organized by constellation and signal. |
| Broadcast ephemerides | `.25p` | Mixed GNSS navigation files used to compute satellite positions and clock corrections. |
| Reference solutions | `.25o.ref` | Post-processed reference solutions from IE. Match the device, time, and reference point when using these files for evaluation. |
| Reference trajectory KML | `.kml` | One KML file per sequence, exported from the X200pm `.ref` file for map viewing. The KML description identifies the source device and reference file. |

### 3.1 File Naming

Sequence directories follow the `YYYYMMDD_NN` naming format. The first eight digits give the collection date, and the last two digits identify the collection session on that day. For example, `20251111_01` is the first collection session on November 11, 2025.

Within a sequence directory, the log, RINEX observation file, and reference solution for the same smartphone share the filename stem `ROVE_YYYYMMDD_NN_<device_label>_<device_id>`. In the example above, `ROVE_20251111_01_K40_01` identifies the K40 with device ID `01`. Files with this stem can be matched across the `.gnsslog`, `.25o`, and `.25o.ref` extensions. The KML file used for map viewing is named by sequence, following the format `<sequence_id>_reference.kml`.

Broadcast ephemeris filenames include the day of year. For example, `brdc3150.25p` is for day 315 of 2025, which is November 11, 2025.

### 3.2 Rover Sequences and Broadcast Ephemerides

After selecting a smartphone RINEX observation file, use its sequence ID to find the corresponding broadcast ephemeris file in the table below. All smartphones in the same sequence use the same ephemeris file.

| Rover sequence ID | Broadcast ephemeris file (`NaviDataset/`) |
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

## 4. Disclaimer

This dataset is intended for research and teaching only. All sensor data and the raw observations used to generate the reference solutions were collected in public areas.

## 5. Contact

This dataset is maintained by **PLANET: Smartphone Positioning Group** at Wuhan University.

For questions or feedback, please contact

- Prof. Wanke Liu — wkliu@sgg.whu.edu.cn
- Dr. Mofeng Lin — mofenglin@whu.edu.cn


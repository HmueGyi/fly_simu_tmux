# $\color{#00c853}{\text{Custom Gazebo Drone Airframe}}$

- **Model:** `~/Desktop/PX4-Autopilot/Tools/simulation/gz/models/<model_name>/`
- **Airframe name:** `<ID>_gz_<model_name>` (မထပ်သော ID ဥပမာ `4022`, `4023`)

## $\color{red}{\text{Step 1: CMakeLists ထည့်ခြင်း}}$

```bash
code ~/Desktop/PX4-Autopilot/ROMFS/px4fmu_common/init.d-posix/airframes/CMakeLists.txt
```
 ထဲတွင် `4021_gz_x500_flow` အောက်မှ ထည့်ပါ:

```cmake
	4021_gz_x500_flow
	4022_gz_x500_mono_cam_down_lidar2d_front
```

> တခြား drone ဆိုလျှင် `4023_gz_<model_name>` ဆက်ထည့်ပါ။

## $\color{red}{\text{Step 2: Airframe ဖိုင်ဆောက်ခြင်း}}$

```bash
code ~/Desktop/PX4-Autopilot/ROMFS/px4fmu_common/init.d-posix/airframes/4022_gz_x500_mono_cam_down_lidar2d_front
```
ဖန်တီးပြီး အောက်ပါအတိုင်း ထည့်ပါ:

```sh
#!/bin/sh
#
# @name Gazebo x500 mono cam down lidar2d front
#
# @type Quadrotor
#

PX4_SIM_MODEL=${PX4_SIM_MODEL:=x500_mono_cam_down_lidar2d_front}

. ${R}etc/init.d-posix/airframes/4001_gz_x500
```

> တခြား drone ဆိုလျှင် ဖိုင်နာမည် `<ID>_gz_<model_name>` နှင့် `PX4_SIM_MODEL` ထဲက `<model_name>` ကိုသာ ပြောင်းပါ။

## $\color{red}{\text{Step 3: Run ခြင်း}}$

- [ ] Run စမ်းသပ်ပါ:

```bash
cd ~/Desktop/PX4-Autopilot
make px4_sitl gz_x500_mono_cam_down_lidar2d_front
```

> တခြား drone: `make px4_sitl gz_<model_name>` (world ပါလျှင် `gz_<model_name>_<world>`)

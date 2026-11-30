# Changelog

本文件的条目原来写在文档站的「版本与支持」页,记录的是需要升级到哪个 commit 之后才有的行为变化(原文形如"某功能需要 `<commit>` 之后的版本"、"`0.0.x` 镜像起包含")。
版本按 Docker 镜像 tag 划分(`ghcr.io/xenserobotics-ai/xense-taccap-lerobot:<tag>`,与 `pyproject.toml` 里 `0.5.1+xtac.<tag>` 同号),每条归属按仓库 `v0.0.x` tag 之间的提交范围核对;每条末尾的短哈希是引入该变化的提交。
格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/),新的在前,分类只用 Added / Changed / Removed / Fixed。

## [Unreleased]

## [0.1.6] - 2026-11-25

按 `v0.1.5..v0.1.6` 之间的提交整理。`v0.1.6` tag 首次打在 `53bab04d`（2026-11-12），之后移到 `805497d7`（SDK 0.5.0），2026-11-25 再移到 `c92c54bc`（SDK 0.5.1 与视触觉方向修复）；2026-11-30 补齐本条目后 tag 指向这次 CHANGELOG 提交，代码与 `c92c54bc` 相同。版本号不变，GHCR 的 `0.1.6` / `latest` 镜像按 tag 构建。

### Changed

- `taccap-gripper` 子模块从 `v0.4.5` 经 `v0.4.6`、`v0.5.0` 升到 `v0.5.1`（`b1e2263f`、`805497d7`、`c92c54bc`），附带固件升到 leader / follower **1.3.1**（协议 V2.11），按 SDK 的 `ota_update.py` 刷写。1.3.1 为腕部相机的 640×480 与 1920×1080 各存一份鱼眼标定；SDK 0.5.1 的 `find_left()` / `find_right()` 可按角色过滤。拉取后重跑 `./setup_env.sh --install`。
- SDK 0.4.6：从夹爪固件 1.2.17 撞车后会把上行帧原样重发，在已拆掉控制串口下拉电阻的从夹爪上两份都完整到达，SDK 此前两份都交付，力位 / 阻抗控制器每收到一份重复状态帧就多走一步、多下发一个目标。现在重复帧被丢弃（计入 `TransportStats.duplicate_data_dropped`）。实测从夹爪 0016s（已拆电阻）推送模式下状态帧从 102.3 Hz 回到 100.0 Hz。

### Fixed

- **视触觉图像方向**：驱动此前用 `np.transpose` 把 SDK 的竖版图（700, 400）转成横版，转置等于顺时针转 90° 再左右翻转，所以经本驱动录的视触觉图与背包采集端左右镜像（接触点、剪切方向都反了）。现在改为顺时针旋转 90°，与背包采集端（taccap-core `RECTIFY_ROTATE_DEG = 270`）一致（`fbca9e0c`、`5ce41f1c`）。新旧录制的视触觉方向不同，不要混进同一个数据集；旧数据集的视触觉帧左右翻转一次即与新版一致。
- 从夹爪（`--robot.role=follower`）可以录制了：此前每帧用读编码器的命令取开口度，而从夹爪固件没有编码器命令（回复 `NACK: InvalidCmd`），连上后马上判定夹爪丢失、0 帧。现在从夹爪改为订阅电机状态流（100 Hz），按设备自己的行程标定换算成 0..1，与 SDK 的 `g.position()` 一致。只读，不使能电机（`fa0ea8fc`）。
- 腕部相机序列号末尾的角色字母大小写都认：升级后的从夹爪腕相机报 `XCA28Z0089S`（大写 `S`），此前找不到腕相机。视触觉序列号同样处理（`fa0ea8fc`）。
- 视触觉序列号带角色后缀的新模组（如 `GSPS01A29Z0023m`）能被发现并打开：此前发现时把后缀截掉，按 `GSPS01A29Z0023` 去开传感器，xensesdk 报 `Bad serial number`。现在保留完整序列号，哪根手指仍按 4 位流水号的末位判断。旧的无后缀序列号不受影响（`644fa4da`）。
- OpenCV 相机先请求 FOURCC（默认 MJPG），再设分辨率与帧率。此前 FOURCC 最后才设，只有 MJPG 才能到目标帧率的相机会在默认 YUYV 下校验帧率失败：新主爪的 1920x1080 腕部相机 YUYV 下只有 5 fps，`--robot.wrist_camera_width=1920 --robot.wrist_camera_height=1080` 连接即报 `failed to set fps=30 (actual_fps=5.0)`。FOURCC 仍在最后再设一次并校验，原有相机行为不变（`e90cab97`）。

## [0.1.5] - 2026-11-06

按 `v0.1.4..v0.1.5` 之间的提交整理。

### Fixed

- 合并数据集（`aggregate_datasets`）不再把纯视频数据集的定长列写成变长列：此前只在有内联图像特征时才按声明的 schema 写 parquet，纯视频数据集（TacCap 录的都是）合并后 `action` / `observation.state` 从 `fixed_size_list<float>[N]` 退化为 `list<float>`，schema 元数据从 `huggingface` 变成 `pandas`，与自己的 `info.json` 不一致且不报错（`4627c1d0`）。新增回归测试（`c6c4cfc6`）。已经合并过的数据集需要重新合并才能恢复定长列。

## [0.1.4] - 2026-11-05

按 `v0.1.3..v0.1.4` 之间的提交整理。

### Changed

- `taccap-gripper` 子模块从 `v0.4.4` 升到 `v0.4.5`，附带固件升到 leader **1.2.7** / follower **1.2.17**（协议 V2.9）。新固件把 IMU / 编码器的设备时间戳改为 1 MHz 时基；SDK 0.4.5 已处理，本仓用的是主机单调时钟，录制不受影响。夹爪固件低于附带版本的按 SDK 的 `ota_update.py` 刷写，刷完主爪拔插 USB、从爪断开 24V 约 2 秒再接上。拉取后重跑 `./setup_env.sh --install`。
- SDK 0.4.5 新增主从爪分时交换（`start_exchange()`）与从爪 IMU 流，本仓暂未启用，录制仍走原来的推送流。

## [0.1.3] - 2026-11-03

从 main 发布，按 `v0.1.1..v0.1.3` 之间的提交整理。许可证声明（`8d9da33c`、`1668948b`）已随 0.1.2 发布，不再列出。

### Added

- `taccap-gripper` 示例新增视触觉查看器 `tactile_sensor.py` 和全链路查看器 `rerun_viewer.py`；`gripper_console.py --rerun` 可以一边用键盘开合从夹爪，一边在 Rerun 里看夹爪状态、腕部相机和视触觉。触觉图像上叠加的是 SDK 自带 `drawMarkerMove` 的 marker flow（SDK 0.4.4，`94868a07`、`12946545`）。在本仓环境里运行要加 `--no-force`：环境不带视触觉推理引擎（`onnxruntime`），只能看图像。

### Changed

- **头显相机键改为 `head_left` / `head_right`**，`videos/` 下的目录随之改名（`d477612f`）。不兼容旧名：读数据集的下游代码要同步改。
- **头显位姿维度改为 `head.{x,y,z,r1..r6}`**（原 `head_camera.*`，即 29 维形态的第 20–28 维），数值与含义不变，与背包导出一致（`3bd59a66`）。不兼容旧名。`--robot.head_camera_*` 配置参数不进数据集，名字不变。
- `taccap-gripper` 子模块从 `v0.4.3` 升到 `v0.4.4`（`32241074`、`94868a07`、`12946545`）。SDK 接口不变，附带固件不变（leader 1.2.6 / follower 1.2.16）；EL05 电机固件随包，`motor_ota_update.py` 支持 EL05。SDK 日志和报错改为英文，按中文报错文本做匹配的脚本要更新。拉取后重跑 `./setup_env.sh --install`。

## [0.1.2] - 2026-11-01

只增加第三方许可证声明，功能与 0.1.1 完全相同。从 `v0.1.1` 拉出发布分支（`release/0.1.2`），只带入许可证声明的提交，未包含 main 上的头显键名改动。

### Added

- 镜像内附第三方许可证声明 `/usr/share/doc/xense-taccap-lerobot/THIRD_PARTY_NOTICES.md`，构建时按实际安装的 deb / conda / Python 包自动生成，并附各 Python 包的许可证原文和本项目 `LICENSE`（`8d9da33c`、`1668948b`）。

## [0.1.1] - 2026-10-13

与文档站 v0.1.1 配套。按 `v0.1.0..v0.1.1` 之间的提交整理。

### Changed

- `taccap-gripper` 子模块从 `v0.4.1` 升到 `v0.4.3`,附带固件 follower 1.2.14 → 1.2.16,leader 仍为 1.2.6(`a5f95c57`、`ae21bb21`)。拉取后重跑 `./setup_env.sh --install`。
- 从夹爪 `ForcePositionController` 跟随流式目标改为按时间插值,不再走走停停;代价是跟踪延迟多约 10ms,目标仍在移动时被挡住进入 `HOLDING_FORCE` 晚约 150ms(SDK 0.4.2)。

## [0.1.0] - 2026-10-07

与文档站 v0.1.0 配套的首个正式版。按 `v0.0.8..v0.1.0` 之间的提交整理。

### Added

- 带头显的双爪独立为机器类型 `xtac_umi_g1`,数据集的 `robot_type` 与录到的状态维度、相机路数一致(`df5d21eb`)。
- `info.json` 写入 `collection_stack`,声明采集来源,下游不必反推(`8732ebf4`)。
- 容器内语音播报:镜像装 eSpeak NG,Compose 映射宿主机 PipeWire/PulseAudio(`6719ba7c`)。
- `CHANGELOG.md`,条目从文档站版本页迁入(`d8d17b79`)。

### Changed

- `taccap-gripper` 子模块从 `3d44440` 逐步升到 `v0.4.1`(附带固件 leader 1.2.6 / follower 1.2.14)(`c9d62a67`…`91c5d49a`)。
- 仓库、子模块与 GHCR 镜像路径改到 `XenseRobotics-AI` 组织(`573b820b`)。
- `check-dataset` 视频帧数改为严格相等,并按方向分级(`369c5097`)。
- tracker→EE 变换统一为一个名字(`62d91b32`)。
- 基础镜像、frontend 与 BuildKit 改用非 Docker Hub 源(`54ccb6e4`、`7cf50357`)。

### Removed

- 不再录制触觉运行时文件 `meta/runtimes/*.bin`(`36a530b4`)。

### Fixed

- 编辑数据集(`delete_episodes` / `split`)不再把重切的视频硬编码成 AV1,与采集同一套编码(`4adbdaa5`)。
- 相机释放前先停读取线程,修复退出时偶发段错误;探测失败时仍会释放传感器(`20064359`、`4dad5f0f`)。
- pico4 去掉没有目录支撑的 aarch64 include 分支(`c14e6d46`)。

## [0.0.8] - 2026-09-02

版本页没有记录这一版,以下按 `v0.0.7..v0.0.8` 之间的提交整理。

### Added

- 数据集与工位绑定:`--robot.id` 写进数据集,`--resume` 续录时校验工位号一致(`dc0861be`)。
- 夹爪编码器 / IMU 改为固件推流,并接通 `_last_obs_timing` 探针(`24657e41`)。
- 录制 session 日志自足:`[session]` / `[slow_frame]` 分相 / `[loop_summary]`(`1e8ac099`)。
- TacVerse 数据集卡片模板及其资源(`f8836dfc`、`3d506521`)。

### Changed

- Rerun 日志移出录制循环,消除 `[slow_frame]` overrun(`160f4141`)。
- Pico 立体轮询 120 Hz 改为 60 Hz,并把丢帧计数接出来(`d3c763cc`)。
- 视频聚合先规划布局再逐文件单次写入(`a872b5ed`)。
- `taccap-gripper` 子模块升到 `3d44440`,URL 统一用 SSH 与正确大小写(`c15729bd`、`31efb9b6`)。

### Removed

- 从未被消费的 `go_start` 事件(`e0a41e84`)。

### Fixed

- 重录时 reset 阶段被跳过,复位动作被录进下一条(`c3b70237`)。
- 图像 / 视频特征的 std 恒为 0;uint8 统计改走精确 bincount(`1ade9315`)。
- 每个 episode 后 `malloc_trim` 回收 SVT 内存;编码线程去掉 PIL 往返(`ef005f9a`)。

## [0.0.7] - 2026-08-27

### Added

- 触觉传感器的 runtime bundle 随数据集落盘到 `meta/runtimes/<SN>-<北京时间>.bin`(一次采集会话一份,每枚约 841 KB),epoch 里的每个传感器指向自己那一份,从 `rectify` 流重建 depth / force / difference 只靠数据集本身即可;没有 `meta/runtimes/` 的老数据集应跳过重建,拿错 bundle 不会报错但结果是错的;参与计算的时间用 epoch 里的 `recorded_at`(`dbbdd08e`)。
- 腕相机鱼眼矫正:新增 `--robot.wrist_undistort`(默认关),开启后 `wrist_cam` 在落盘前按夹爪 flash 里的内参矫正,没标定的夹爪回退到 SDK 参考内参并告警;`meta/hardware.json` 每个 unit 多一项 `wrist_undistort`,录到一半改设置会另起一个 epoch,老数据集没有这一项等同于原始鱼眼(`e5b4445a`)。
- `libusb-dev` 列为独立的安装项,`setup_env.sh` 在缺 `libusb-0.1.so.4` 时告警(只告警不中断);缺它或版本落后时相机连不上且报错不提 libusb,内核更新后需 `sudo apt install -y --only-upgrade libusb-dev libusb-1.0-0`(`9a4d696b`)。

### Changed

- `meta/hardware.json` 从扁平的 `units` 改为 `epochs` 数组,每段记 `from_episode` / `to_episode`(左闭右开)、`recorded_at`、`robot_id`、`role`、`units`;续录时换了夹爪或传感器,旧段在当前集数处封口、新段接上。旧版本只打一条告警并把换后的每一集记在旧设备名下。读取端把老文件当成一个开口 epoch(`from_episode` 0、`to_episode` `null`)(`052eb354`)。
- 头显相机默认分辨率改为 640x480,与头显 APP 的出厂默认一致;`1024x768` / `1280x960` 仍可用。此前采集端只认后两档,头显停在默认 640 时 `--robot.enable_head_camera=true` 会因首帧尺寸不符连不上,`--robot.head_camera_width=640` 也会被判错(`4b5f5cea`)。
- SDK 子模块升到 0.1.9(`3dac16a`),`firmware/` 附带固件镜像 leader 1.2.2 / follower 1.1.5(本地工具链编译,`manifest.json` 的 `build` 为 `local`),修掉命令通道活锁、日志阻塞实时任务、上电越界写三个主从共用代码里的缺陷;刷完必须断电重插(`e1cebea0`)。随后子模块 pin 前移到 `a3382db`(`d1b9e79a`)。

### Removed

- `usbutils` 从推荐安装列表移除,`lsusb -t` 那半段排查说明一并去掉(`9a4d696b`)。

### Fixed

- 语音播报的阻塞调用加 10 秒上限,容器里自行装了语音合成器也不会把录制卡在收尾那一步(`d1ad7140`)。

## [0.0.6] - 2026-08-12

镜像里采集程序的行为、数据格式和三个 SDK 与 0.0.5 相同;升级不改变已录数据,也不需要重新标定。

### Added

- `.env` 里设 `LEROBOT_DATA_DIR` 可把数据集直接写进宿主机目录,不用再从容器里拷出来;不设时仍用具名卷 `lerobot-data`(`89239c71`)。

### Changed

- `compose.yaml` 从 `gpus: all` 改为 `runtime: nvidia`:此前容器能跑 CUDA,但 NVIDIA 的 Vulkan ICD 不会被注入,Rerun 窗口起不来(`Failed to create surface`);改后要求 NVIDIA runtime 已注册进 Docker,否则报 `Unknown runtime specified nvidia`(`d1ed6d46`,修正于 `93beb2aa`)。

### Removed

- `lerobot-teleoperate` 的 `--dryrun`,它只打印一句话、从不生效;脚本里带着它现在会报未知参数(`d46fcf66`)。

### Fixed

- 语音播报失败不再中断录制:此前镜像里没有 `spd-say`,第一集播报就抛异常、收尾再抛一次,进程直接崩掉,容器里等于录不了;修好后只告警一次,不必再带 `--play_sounds=false`。镜像装了 `speech-dispatcher` 但刻意不装语音合成器,播报被安全跳过(`94597ba2`)。
- 录出来的视频对非 root 可读:此前 `.mp4` 落盘为 `0600 root`(拼接用临时文件的权限在移动时被保留),非 root 导出时只有 `.mp4` 报 `Permission denied`;权限取决于录数据时的镜像,老数据仍需以 root 拷出再 `chown`(`dac15f74`)。
- 容器里 `mamba activate` 不再提示 `Shell not initialized`(`bebb7f7c`)。

## [0.0.5] - 2026-08-11

只有安装方式变了,镜像里的采集程序和三个 SDK 与 0.0.4 相同;已装好 0.0.4 的机器没有必须升级的理由,采集进行到一半时不要动。

### Changed

- Docker 改为默认从 GHCR 拉取:`compose.yaml` 默认镜像为 `ghcr.io/xenserobotics-ai/xense-taccap-lerobot`,`.env` 只需写 tag 一行;`.tar` 离线包仍支持但不再是默认路径。旧版本默认镜像是本机构建的名字,要拉 GHCR 必须同时写 `LEROBOT_IMAGE` 和 `LEROBOT_IMAGE_TAG`,只改 tag 不生效(`854d4cdf`)。

## [0.0.4] - 2026-08-10

### Added

- Docker 交付路径:交付目录、`install_customer.sh`、`compose.yaml`(`9387ef05`)。
- Pico4 头显相机(视频帧经 XenseVR PC Service v0.2.0 转发),`--robot.enable_head_camera` 在单夹爪上可用;Rerun 的 `/world` 3D 视图不再画 TRACKER 坐标系和虚线(PR #9,`ffc94d53`)。
- `--robot.id` 变成必填,漏了在解析命令行时就退出;录制时向数据集写 `meta/hardware.json`(夹爪固件 SN + 触觉 SN),旧版本的数据集没有这个文件,说不出自己是哪套硬件采的(`e8146c4e`)。
- `--robot.id` 可以只填数字,按 `--robot.type` 自动补前缀(`0` → `taccap_0` / `bi_taccap_0`);写全的形式新旧版本都接受(`04812536`)。
- `setup_env.sh --install` 先检查 `build-essential` / `cmake` / `pkg-config` / `git` / `curl` 在不在,缺了直接停下并打印该敲的 apt 命令;此前缺包要到编译阶段才报出来(`2892929a`)。
- 新增 `--display_image_every_n`(`f491cae5`)。
- SDK 子模块升到 0.1.7,`firmware/` 随仓库附带已发布的固件镜像(leader 1.2.0 / follower 1.1.0,命令集 V2.1);刷写与刷后校验需 SDK ≥ 0.1.7(`373ff74b`)。

### Changed

- 未做行程标定的主夹爪被直接拒绝连接,不再需要自己判断标没标过;旧版本没有这道拦截,要自己确认 `gripper.pos` 张到底能到 `1.0` 再开录(`4fb5b79b`)。
- `head_camera.*` 头显位姿从"仅观测"改为同时也是动作;`--display_compressed_images` 默认值从 `true` 改为 `false`,开 `--display_data=true` 时不再默认走 JPEG 压缩(`f491cae5`)。
- Pico4 的 C SDK(`libPXREARobotSDK.so`)改从已安装的 `.deb`(`/opt/apps/roboticsservice/SDK`)里取,`.deb` 基线提到 v0.2.1;递归克隆从约 33 MiB 降到约 1.6 MiB,安装不再链接 gRPC 静态库,`--install` 也不再现编译这个库(`42b44066`)。
- `--dataset.vcodec=auto` 通过真开一次编码会话判断有没有硬件编码器,没有 NVIDIA 驱动的主机自动落到 `libsvtav1`;旧版本要显式写 `--dataset.vcodec=libsvtav1`(`3b9d2deb`)。
- 子模块 URL 从 `git@github.com:` 改为 `https://`,没有 GitHub SSH key 的机器也能拉;老 clone 的 `.git/config` 还记着旧 URL,需 `git submodule sync --recursive` 一次(`ffc94d53` 之后;文档提交 `ac70e683`)。
- SDK 子模块升到 `83314c8`,附带固件 leader 1.2.1 / follower 1.1.1,无协议变化(`fc9e9b93`)。

### Removed

- Insight 头显相机链路,由 Pico4 头显相机取代(`ffc94d53`)。
- `third_party/XenseVR-PC-Service` 子模块(`42b44066`)。

## [0.0.3] - 2026-08-01

版本页从这一版之后才开始按 commit 记录变更,此处无条目。

[Unreleased]: https://github.com/XenseRobotics-AI/xense-taccap-lerobot/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/XenseRobotics-AI/xense-taccap-lerobot/compare/v0.0.8...v0.1.0
[0.0.8]: https://github.com/XenseRobotics-AI/xense-taccap-lerobot/compare/v0.0.7...v0.0.8
[0.0.7]: https://github.com/XenseRobotics-AI/xense-taccap-lerobot/compare/v0.0.6...v0.0.7
[0.0.6]: https://github.com/XenseRobotics-AI/xense-taccap-lerobot/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/XenseRobotics-AI/xense-taccap-lerobot/compare/68bd7b2c...v0.0.5
[0.0.4]: https://github.com/XenseRobotics-AI/xense-taccap-lerobot/compare/fc2621f7...68bd7b2c
[0.0.3]: https://github.com/XenseRobotics-AI/xense-taccap-lerobot/commit/fc2621f7

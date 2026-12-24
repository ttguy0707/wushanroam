<div align="center">

# 五山漫游 · Wushan Roam

**从南门出发，飞过东湖，在夜幕下回望五山。**

华南理工大学五山校区数字漫游　·　Windows x64　·　Godot 4.5

[**下载 Windows 安装包**](https://github.com/ttguy0707/wushanroam/releases/latest/download/WushanRoam-Setup-x64.exe)　·　[查看全部版本](https://github.com/ttguy0707/wushanroam/releases)　·　[下载 Blender 模型](#下载与安装)

![五山漫游主菜单，背景为从东湖上空俯瞰五山校区的游戏画面](images/start.png)

</div>

> [!IMPORTANT]
> **本项目仅用于个人学习、三维建模实践与技术交流。** 这是个人制作的非官方作品，与华南理工大学、华南农业大学及相关机构无隶属或合作关系，未经校方官方认证或背书。校名、校徽和地标用于识别场景。
>
> 场景参考了不同时期的影像与地图，部分立面、地形和校外远景经过推断或简化。请勿用于现实导航、测绘、通行判断或代替校方信息。第三方素材的权利与许可见文末。

## 第一次来，试试这条路线

当前版本专注于**上帝视角自由飞行**。没有任务倒计时，也不需要解锁地点。沿树荫缓慢前行，或直接升到屋顶上方，飞得越高，移动越快。

### 01　从南门走到一号楼

开始游戏后，镜头正对南门校名石。按住 **E** 越过石头，再用 **W** 沿中轴向前。按 **C** 放慢速度，可以近看门柱、树影和外廊。想直接去一号楼，按数字 **3**。

| 南门校名石 | 中山路 |
| :--- | :--- |
| ![校名石与两侧花坛](images/south.jpg) | ![中山路树荫下的道路](images/avenue.jpg) |
| **图书馆正面** | **一号楼与升旗台** |
| ![图书馆立面与柱廊](images/library.jpg) | ![一号楼与升旗台](images/flag.jpg) |

### 02　停在东湖上空，看一天的光线

按 **M** 搜索「东湖」，转动鼠标把湖岸和屋顶放进同一画面。按 **N** 切到下一个时段，**Shift + N** 可以倒回。喜欢某一刻的光线，按空格暂停时间。这四张实机截图使用同一个机位。

| 清晨 | 正午 |
| :--- | :--- |
| ![东湖清晨](images/east-am.jpg) | ![东湖正午](images/east-noon.jpg) |
| **傍晚** | **入夜** |
| ![东湖傍晚](images/east-dusk.jpg) | ![东湖夜景](images/east-night.jpg) |

### 03　绕过西湖，向北飞

从西湖上空辨认教学楼和水岸之间的小路。按 **8** 跳到北湖，或按 **9** 俯瞰校园中轴。按 **F8** 打开平滑航拍，**H** 隐藏界面，**F9** 保存画面。

| 西湖与教学楼 | 三十三、三十四号楼 |
| :--- | :--- |
| ![西湖沿岸的校园建筑群](images/west.jpg) | ![三十三与三十四号楼之间的连廊](images/arcade.jpg) |
| **北湖** | **东莞庄路天桥** |
| ![北湖湖面与岸线](images/north.png) | ![夜间的天桥与街道](images/bridge.jpg) |

![从校园上空望向广州城市天际线](images/skyline.jpg)

*以上场景和界面均来自 Windows 版实机。图集采用自由飞行和预设摄影机拍摄，显示效果会随设备与画质设置变化。*

## 下载与安装

**游玩只需下载第一个文件。** 模型供单独研究，运行游戏无需安装 Blender 或 Godot。

| 下载 | v1.0.0 大小 | 内容 |
| --- | ---: | --- |
| [**WushanRoam-Setup-x64.exe**](https://github.com/ttguy0707/wushanroam/releases/latest/download/WushanRoam-Setup-x64.exe) | 279.24 MiB | 完整 Windows 安装程序 |
| [Wushan-static.blend](https://github.com/ttguy0707/wushanroam/releases/latest/download/Wushan-static.blend) | 215.48 MiB | 校园静态场景的 Blender 原始建模文件 |
| [BookGate.blend](https://github.com/ttguy0707/wushanroam/releases/latest/download/BookGate.blend) | 0.81 MiB | 华南农业大学西南门书页墙的 Blender 原始建模文件 |

两个模型可分别打开。运行时生成的街道细节、植被、灯光与飞行控制由游戏引擎处理，直接打开模型看到的效果会与实机不同。本仓库公开项目介绍和实机图，完整开发工程未公开。GitHub 自动生成的 **Source code** 压缩包不包含游戏或建模文件。

1. 准备 64 位 Windows 10 或 11、支持 Vulkan 的显卡和对应驱动，建议至少预留 1 GiB 磁盘空间。
2. 在 [Release 页面](https://github.com/ttguy0707/wushanroam/releases/latest) 核对文件名与 SHA-256，运行安装程序并选择安装位置。当前安装包未进行代码签名。
3. 从桌面或开始菜单启动「五山漫游」。金色进度条和上方的提示会随加载阶段更新，完成后点击 **开始游戏**。
4. 如需卸载，在 Windows「设置 → 应用」中找到「五山漫游」。

<details>
<summary>如何核对下载文件的 SHA-256？</summary>

在安装包所在文件夹打开 PowerShell，运行以下命令，将结果与对应 Release 公布的值逐位比对。如不一致，请勿运行该文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\WushanRoam-Setup-x64.exe
```

</details>

| 载入校园 | 按 Esc 调整画质 |
| :--- | :--- |
| ![载入时的金色进度条和当前阶段](images/loading.png) | ![流畅、标准和清晰三个画质预设](images/settings.png) |

## 飞行手册

| 操作 | 键位 |
| --- | --- |
| 前后左右移动 · 上升 / 下降 | **W A S D** · **E / Q** |
| 加速 · 慢行 | 按住 **Shift** · 按住 **C** |
| 转动视角 · 变焦 | 鼠标或方向键 · 鼠标滚轮 |
| 打开设置与键位帮助 · 返回 | **Esc** |
| 搜索地点 · 跳转预设机位 | **M** · 数字 **1–9**，其中 **1** 回南门 |
| 垂直俯视 · 全校鸟瞰 | **P** · **Home** |
| 切换时段 · 暂停时间 · 改变时间流速 | **N** 或 **Shift + N** · **空格** · **Backspace** |
| 切换画质 · 全屏 | **V** · **F11** |
| 释放或锁定鼠标 · 隐藏或显示信息 | **Tab** · **H** |
| 航拍模式 · 截图 | **F8** · **F9** |

截图默认保存在 Windows「图片」目录下的 `Wushan` 文件夹。航拍模式会增加显卡负载，画面不流畅时可关闭航拍，在 Esc 菜单选择「标准」或「流畅」。画质选择会保留到下次启动。

<details>
<summary>展开地点搜索和键位帮助实机图</summary>

![按 M 打开地点搜索](images/places.png)
![设置菜单中的键位帮助](images/help.png)

</details>

## 资料来源与使用说明

项目以学习为目的发布，不出售安装包。请勿冒充校方发布、以官方名义宣传或将本作品打包售卖。公开下载不意味着获得校徽、商标、字体及其他第三方内容的使用授权。各项素材按其原有许可使用，以下学习用途说明不改变开放许可已授予的权利。

### 地图与实景核对

| 参考来源 | 核对内容 |
| --- | --- |
| [高德地图](https://www.amap.com/) · 3D 地图与卫星影像 | 对照建筑位置、朝向、道路走向和相邻地块的布局 |
| [哔哩哔哩（bilibili）](https://www.bilibili.com/) · 校园航拍、校巴第一视角与校园 Vlog | 沿行进路线核对坡道起伏、路口衔接、校门通道和沿途绿化 |
| [小红书](https://www.xiaohongshu.com/) · 校园实拍照片与视频 | 近距离核对建筑立面、出入口、题字、围栏和街边设施 |

感谢记录校园日常的拍摄者和分享者。不同年份的实拍可能呈现不同的布置，场景尽量采用平日状态。上方图集均为游戏实机截图。

### 地图数据、模型与其他素材

| 来源 | 使用范围与处理 |
| --- | --- |
| © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) | 道路、围墙与建筑轮廓，裁切并调整局部步道，派生数据沿用 ODbL |
| Geezer565 [《云游华园》](https://github.com/Geezer565/scut-campus-walk) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | 部分场景与布局参考，在此基础上调整了建筑、地形、材质和照明 |
| [Liuxingy 原照](https://commons.wikimedia.org/wiki/File:华南理工大学五山校区南门石碑后文字.jpg) 与 [Geezer565 字形轮廓](https://github.com/Geezer565/scut-campus-walk/blob/main/modeling/wushan/tablet.json) | 南门石碑背文字形经坐标调整、分色和栅格化，衍生字形按 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 提供 |
| Meta 与 WRI [High Resolution Canopy Height Maps v2](https://registry.opendata.aws/dataforgood-fb-forestsv2/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | 裁剪、重投影和平滑后参考树位和树冠比例，原影像 © 2016 Vantor |
| Zhu 等 [GlobalBuildingAtlas](https://doi.org/10.5194/essd-17-6647-2025) | 对照周边建筑高度，远景体量经过简化 |
| [华南农业大学学校标识](https://www.scau.edu.cn/xxbs_17923/list.htm) | 校名与标识的场景参考 |

Godot、Three.js、EZTree 等第三方组件的许可文本，以及南门石碑背文字形和来源说明，随安装包放在 `Notices` 目录。

## 反馈

欢迎通过 [Issues](https://github.com/ttguy0707/wushanroam/issues) 提交问题。场景偏差请附地点、视角和截图，性能问题请附显卡、分辨率、画质预设和复现步骤。涉及素材署名或权利的问题，请提供对应画面和来源链接，便于核查。

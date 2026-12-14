**简体中文** | [English](README.en.md)

# XBOX OG NINJA×DOA PC Launcher

初代 Xbox《忍者龙剑传》《死或生》《天诛》三个系列共七作的非官方 Windows 原生移植：一个启动器、一个包，从你自己的游戏镜像安装。

| 系列 | 作品 |
|---|---|
| 忍者龙剑传 | 黑之章（美版、日韩版、欧版原版，基本版 va-zh-x2，飓风版 vb-zh-x2.1 / vb-jp-x2.1）；忍者龙剑传（2004）（美版、欧版光盘与联网更新，日版店头体验版，飓风包） |
| 死或生 | 死或生 1 终极版、死或生 2 终极版、死或生 3（美、欧、日、亚洲版）、死或生 沙滩排球 |
| 天诛 | 天诛 参（日版、美版、欧版英文 / 法文；1.1.0 起） |

**下载**：[最新发布](https://github.com/akirahayabusa/xbox-og-ninja-x-doa-pc-launcher-release/releases/latest)。
这个仓库只用来发布程序；源码（GPL-2.0）在 [xbox-og-ninja-x-doa-pc-native-port](https://github.com/akirahayabusa/xbox-og-ninja-x-doa-pc-native-port)。

以前分开发布的两个移植合成了这一个：
[忍者龙剑传移植](https://github.com/akirahayabusa/ngb-pc-native-port-release)（最后一版 3.0.0）和
[死或生移植](https://github.com/akirahayabusa/DOA123x-xbox-collection-pc-native-port)（最后一版 1.1.0）。版本号从 1.0.0 重新开始。

## 开始

1. 解压到一个新文件夹，运行 `XBOX OG NINJA x DOA PC Launcher.exe`。
2. 左上角选系列和作品，在「安装」页从自己的游戏镜像安装。
3. 玩过以前的移植：在「安装」页的「从旧版文件夹迁移」选原来的文件夹，设定、存档、备份、联网主机会搬过来，已装的游戏直接用，旧文件夹不动。

不含任何游戏数据。详细说明在发布包里的 `README.md`（含「天诛 参」一节）、`README-Ninja-Gaiden.md`、`README-DOA.md`。

## 截图

<p>
<img src="screenshots/black_title.jpg" alt="黑之章" width="32.3%">
<img src="screenshots/ng04_title.jpg" alt="忍者龙剑传（2004）" width="32.3%">
<img src="screenshots/black_ruins.jpg" alt="黑之章 游戏中" width="32.3%">
</p>
<p>
<img src="screenshots/doa1_arcade.jpg" alt="死或生 1 终极版" width="24%">
<img src="screenshots/doa2_story.jpg" alt="死或生 2 终极版" width="24%">
<img src="screenshots/doa3_stage.jpg" alt="死或生 3" width="24%">
<img src="screenshots/doax_vacation.jpg" alt="死或生 沙滩排球" width="24%">
</p>

## 法律声明

本项目与 Koei Tecmo、Team NINJA、FromSoftware、Activision 及 Microsoft 无关，也未获其认可。Ninja Gaiden 和 Dead or Alive 是
Koei Tecmo 的商标，Tenchu（天诛）是 FromSoftware 的商标，Xbox 是 Microsoft 的商标。发布包不含游戏代码或数据，请使用自己合法取得的游戏。

程序以 GNU 通用公共许可证第 2 版或（由你选择）任何更新的版本发布，见 `LICENSE`。

## 致谢

- [black-pc](https://github.com/Spark198rus/black-pc)（Spark198rus）：本项目所基于的加载器，原本是《黑煞》（BLACK，
  2006 年的射击游戏，并非《忍者龙剑传 黑之章》）的原生移植。
- [ngbrecomp](https://github.com/gamboozino/ngbrecomp)（GPL-2.0）：忍龙主程序的 D3D 符号表，以及几处做法的参考（按本项目的结构重新实现，没有复制代码）。逐条说明见源码仓库 README 的「致谢」。
- [xemu](https://xemu.app)、[Cxbx-Reloaded](https://github.com/Cxbx-Reloaded/Cxbx-Reloaded)、[XbSymbolDatabase](https://github.com/Cxbx-Reloaded/XbSymbolDatabase)、
  [genma-pc](https://github.com/w1284603830/genma-pc)、[SDL3](https://libsdl.org)。

开发：哈雅布撒（b 站）

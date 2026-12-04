<img src="./docs/images/lumen.svg" alt="LUMEN 白色灯泡标识" width="192">

# LUMEN · grandMA3 Processing Unit XL 硬件资料

本仓库收录 PU-XL 的八口 DMX 工程、R50 机箱、E11-45U 运算主板与 KYX-050-A 五寸屏配套资料。建档日期为 2026-12-04。

[整套资料下载（ZIP）](https://github.com/LUMEN-Commune/grandma3-processing-unit-xl-hardware/archive/refs/heads/main.zip) · [文件校验清单](./SHA256SUMS.txt)

## PU-XL 实机运行照片

![PU-XL 前面板实拍，SysMon 界面下方显示 A 至 H 八个 DMX 端口均为 Out](./docs/images/pu-xl-sysmon-front.jpg)

## R50 外壳与装配

![R50 机箱与 LUMEN 面板标识](./docs/images/r50-front.png)

[查看前面板 LUMEN 标识近景](./docs/images/r50-front-detail.png)

![R50 后板丝印与 DMX 接口位置](./docs/images/r50-rear.png)

![R50 开盖总装与后部 DMX 板](./docs/images/r50-open.png)

[下载 R50 LUMEN 板壳装配包](./enclosure/R50-LUMEN.zip) · [查看装配定位图](./enclosure/R50-assembly.pdf)

[前面板 1:1 丝印](./enclosure/R50-front-print.svg) · [后面板 1:1 丝印](./enclosure/R50-rear-print.svg) · [LUMEN 白墨矢量母版](./enclosure/LUMEN-white-master.svg)

R50 定位图采用 R3 实钻板框与安装孔作为机械基准。四根 DMX 板支柱高 15.90 mm，板顶基准 Z18.60 mm。后板八个 XLR 中心距 23 mm。装配包附有 G/H 口和 USB 局部试片。桌面 DMX 工程单独列在下方，两个归档各自保留其版本依据。

## DMX 工程

[下载嘉立创 EDA 专业版原生工程](./pcb/grandMA3%20processing%20unit%20XL-dmx.eprj2)

工程文件为 `grandMA3 processing unit XL-dmx.eprj2`。下载单个文件时，在 GitHub 文件页选择 **Download raw file**。

## 主板与屏幕

| 硬件 | 型号与用途 | 原始资料 |
| --- | --- | --- |
| 运算主板 | 实机刷机档案采用铭微科技 E11-45U 型号。两份系列文档的封面型号为 E-45U。 | [主板规格书（3 页）](./docs/motherboard/E-45U-specification.pdf) · [主板说明书（35 页）](./docs/motherboard/E-45U-manual.pdf) |
| 五寸液晶屏 | KYX-050-A，800 × 480，24 位并行 RGB。液晶有效区 108 × 64.8 mm。 | [屏幕规格书](./docs/display/KYX-050-A-specification.pdf) |
| 屏幕转接板 | RT-01，LVDS 输入，40 针 RGB 接口输出。 | [转接板规格书与接口定义](./docs/display/RT-01-LVDS-to-RGB40-specification.pdf) |

| 主板规格 | 屏幕参数 | 转接板尺寸 |
| --- | --- | --- |
| [![E-45U 规格页](./docs/images/motherboard-spec.png)](./docs/motherboard/E-45U-specification.pdf) | [![KYX-050-A 参数页](./docs/images/panel-spec.png)](./docs/display/KYX-050-A-specification.pdf) | [![RT-01 尺寸页](./docs/images/adapter-board.png)](./docs/display/RT-01-LVDS-to-RGB40-specification.pdf) |

## 屏参与 BIOS

| 文件 | 对象与用途 |
| --- | --- |
| [UEFI 组合刷机包](./firmware/PU-E11-45U-B1-KYX050-UEFI.zip) · [原包使用说明](./firmware/使用说明.txt) | E11-45U 搭配 KYX-050-A 的首板验证版，内含 B1 BIOS、屏参和更新工具。 |
| [KYX050V1.bin](./firmware/panel/KYX050V1.bin) | CH7511B 外部屏参 EEPROM 镜像，8 KiB。 |
| [BIOS-B1.bin](./firmware/bios/BIOS-B1.bin) | E11-45U 主板 B1 BIOS，8 MiB。 |

B1 镜像已有编程器写入、完整回读一致的记录。2026-10-26 实机验收记录确认 PU-XL 的 800 × 480 界面正常显示。组合 U 盘包的 AFU 板内写入流程仍待首板实机验证。两个独立下载的 BIN 均与组合包内对应文件逐字节一致。

[查看文件 SHA-256 校验清单](./SHA256SUMS.txt)

## 交流群

[加入流民公社 Telegram 交流群](https://t.me/+mGVyv-TOj7k0YjM1)

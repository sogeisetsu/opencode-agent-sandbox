# 腾达 BE3600U、小米 AX3000T 等路由器能否刷 OpenWrt

> 类别：路由器固件兼容性（`domain-notes/openwrt-routers`）。
> 依据：用户提供的调研摘要（含拆机口径）＋ 2026-12-31 公开检索抽核（OpenWrt Wiki 设备页、OpenWrt 论坛、社区固件介绍）。公开来源已核对部分标**文档级**；拆机数值与社区移植细节标**文档级（用户材料）**，未独立复现。
> 有效窗口：固件支持状态与硬件版本强相关，下单/刷机前重新核对 OpenWrt 官方设备页与社区帖。

## 一句话

酷安平价榜里的路由器：**腾达 BE3600U 不能刷 OpenWrt；中国电信 TYFZA1 能刷但只是社区移植、风险高；小米 AX3000T 是 OpenWrt 官方支持（仅 RD03/RD23，新版 RD03 v2 不支持）**。小猿 S1 刷的是文石系统，不是 OpenWrt。

## 结论表

| 型号 | 能否刷 OpenWrt | 支持性质 | 硬件 / 条件 | 备注 |
|---|---|---|---|---|
| 腾达 BE3600U（对应腾达泰山 BE3600 Ultra / BE3） | 不能 | 无 OpenWrt 官方支持，也无成熟社区固件 | 创耀 TR6560 双核 A9 1.2GHz、256MB DDR3、拆机 16MB 闪存、4 个千兆口、无 2.5G（拆机口径） | TR6560 目前只有厂商 BSP 分支；不建议等/硬刷 |
| 腾达泰山 BE7200 Ultra | 能 | 第三方 / 社区固件（OpenWrt / ImmortalWrt 系） | MT7987A、128MB 闪存（公开参数） | 不要与 BE3600 混刷 |
| 中国电信 TYFZA1 光猫 | 能（社区移植） | 非 OpenWrt 官方支持（PonWRT-TYFZA1 / ImmortalWrt） | 需要 Telnet、U-Boot、整片备份 | 引导区写坏后只能由专业工具恢复，风险高 |
| 小米 AX3000T | 能（官方） | OpenWrt 官方支持 | MT7981B、128MB NAND、256MB RAM；仅 RD03 / RD23 | 新版 RD03 v2 不支持；1.0.106 固件可能需要先降级 |

## 逐个说清楚

### 腾达 BE3600U：不能刷

- BE3600U 对应腾达泰山 BE3600 Ultra（BE3）。**文档级（用户材料）**
- 拆机口径：创耀 TR6560 双核 A9 1.2GHz、256MB DDR3、16MB 闪存、4 个千兆口、无 2.5G。**文档级（用户材料）**
- 没有 OpenWrt 官方支持，也没有成熟社区固件；TR6560 只有厂商 BSP 分支（香蕉派 BPI-WiFi6），码头板未移植。**文档级（用户材料；公开检索未找到相反证据）**
- 能刷的是**腾达泰山 BE7200 Ultra**（MT7987A、128MB 闪存），自带社区 OpenWrt/ImmortalWrt 系固件；两者不要混刷。**文档级**

### 小米 AX3000T：官方支持，但认硬件版本

- OpenWrt 官方设备页列出 RD03 / RD23：MT7981B、2 核 1.3GHz、128MB NAND、256MB RAM，官方镜像为 `mediatek/filogic`。**文档级**
- 新版 **RD03 v2 不在官方支持范围**，硬件已改（社区为 IPQ5018 做了非官方移植），不要用 RD03 / RD23 的固件混刷。**文档级**
- 较新的原厂固件（如 CN 1.0.106）可能要先降级才能刷入；具体以官方设备页的固件版本表为准。**文档级**
- 社区另有一种改装 U-Boot 的刷法，属非官方路径，按官方页面的安装说明走更稳。**文档级**

### 中国电信 TYFZA1 光猫：社区移植，不是官方支持

- 可以刷，但走的是社区移植（PonWRT-TYFZA1 / ImmortalWrt），不是 OpenWrt 官方支持。**文档级（用户材料）**
- 流程需要 Telnet、U-Boot 与整片备份；引导区写坏后只能由专业工具恢复，风险高。**文档级（用户材料）**

### 不是路由器的那些

- 小猿 S1 学习机刷的是文石系统，不是 OpenWrt。
- 磁轴/机械键盘、充电器、充电宝、手环都不是路由器，不涉及 OpenWrt。

## 刷机前核对清单

1. 先对**准确型号 + 硬件版本**（如 AX3000T 的 RD03 / RD23 / RD03 v2），再查 OpenWrt 官方设备页是否列出。
2. 区分「OpenWrt 官方支持」「社区移植」「厂商 BSP」三种性质，不混用。
3. 备份原厂固件与引导区；确认变砖后的恢复手段。
4. 同芯片不等于可互刷，不要跨型号套固件。

## 未核实项

- 中国电信 TYFZA1 的社区移植细节（PonWRT-TYFZA1 / ImmortalWrt、Telnet/U-Boot 流程）来自用户材料，本次公开检索未独立复核。
- 腾达 BE3600U 的 16MB 闪存来自拆机口径；有第三方参数页写 128MB，未确认；不影响「目前不能刷 OpenWrt」的结论。
- TR6560 仅有厂商 BSP 分支（香蕉派 BPI-WiFi6）未逐项核对上游源码。
- 固件支持状态与硬件版本相关，可能随时间变化；刷机有失联风险。

## 公开抽核来源（2026-12-31）

- OpenWrt Wiki：Xiaomi AX3000T（<https://openwrt.org/toh/xiaomi/ax3000t>）、Techdata（<https://openwrt.org/toh/hwdata/xiaomi/xiaomi_mi_router_ax3000t>）
- OpenWrt 论坛：OpenWrt support for Xiaomi AX3000T（<https://forum.openwrt.org/t/openwrt-support-for-xiaomi-ax3000t/180490>）
- 腾达泰山 BE3600 Ultra 拆解（<https://zhuanlan.zhihu.com/p/2107106695600252046>）
- 腾达泰山 BE7200 Ultra 刷机教程（<https://mao.fan/article/495>）
- Xiaomi AX3000T RD03v2 非官方移植项目（<https://github.com/ADCDS/openwrt-xiaomi-ax3000t-rd03v2>）

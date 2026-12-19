# 爱弥斯 · 星海共鸣

给自己的九号 Mz MIX 2025 款做了两套《鸣潮》仪表主题。一个把爱弥斯放进了唱片里，另一个做成了机甲驾驶舱。两套都能跟着档位换形态，右上角还有只戴墨镜的飞行雪绒。

**主题 v1.1.0 适配仪表固件 MiOS v1.6.0**　[下载新版](https://github.com/huoranxuanyuan/MiOS-NTM-Aemeath/releases/tag/v1.1.0) · [更新日志](CHANGELOG.md)

> 仪表还是 MiOS v1.5.0 的车友，请用 [主题 v1.0.0](https://github.com/huoranxuanyuan/MiOS-NTM-Aemeath/releases/tag/v1.0.0)。只更新手机上的 miosflasher，旧固件仍然显示不了新版的部分指示灯。

| 星海唱片 · E 档 | 隧者装甲 · C 档 |
| :---: | :---: |
| ![星海唱片，普通爱弥斯](previews/record.png) | ![隧者装甲，爱弥斯机甲形态](previews/armor.png) |
| [下载星海唱片 v1.1.0](themes/MiOS-NTM-Ameath-星海唱片.ntm?raw=true) | [下载隧者装甲 v1.1.0](themes/MiOS-NTM-Ameath-隧者装甲.ntm?raw=true) |

## 📌 NTM 主题制作工具与致谢

> **工具仓库**　[shaun071212-cell/MiOS-NTM-Theme-Design](https://github.com/shaun071212-cell/MiOS-NTM-Theme-Design) · [在线主题编辑器](https://shaun071212-cell.github.io/MiOS-NTM-Theme-Design/)
>
> **固件与刷写软件**　[ampm801031-ux/ninebot-tft-miui-firmware](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware) · [MiOS 与 miosflasher v1.6.0 下载](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware/releases/tag/v1.6.0)

特别感谢 **[@shaun071212-cell](https://github.com/shaun071212-cell)（骑九号的沈）** 开发并开源 NTM 动态主题制作工具，感谢 **[@ampm801031-ux](https://github.com/ampm801031-ux)** 分享 MiOS 仪表固件和 miosflasher 刷写软件。

切档动画参考了 EVA，车速布局参考了 [KTM 赛道主题](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware/tree/main/themes/ktm_track_big)。也感谢 [@zyfzsi](https://github.com/zyfzsi) 和 [NinebotDash 社区](https://github.com/zyfzsi/NinebotDash-Themes) 的各位作者分享作品。

## 这次加了玩家模式和胎压

上次有车友问[玩家模式和胎压能不能加上](https://github.com/huoranxuanyuan/MiOS-NTM-Aemeath/issues/1)，这次两套都加上了。X1 叫「远航星」，X2 叫「拉海洛」。

| X1 · 远航星 | X2 · 拉海洛 |
| :---: | :---: |
| ![星海唱片 X1 玩家模式](previews/record-x1.png) | ![隧者装甲 X2 玩家模式](previews/armor-x2.png) |

有胎压数据时，顶栏会在 READY 右边显示读数。只收到一个轮子的数据就只显示那一个，两个都没有就收起来。胎温可以在「功率」页查看。来电和车辆提醒放在右上方，给左边的车速留出位置。

| 功率页 · 胎压和胎温 | 蓝牙来电 |
| :---: | :---: |
| ![功率页显示前后轮胎压与胎温](previews/tire-pressure.png) | ![蓝牙来电提示](previews/incoming-call.png) |

我在自己的 Mz MIX 2025 款上试过这两套主题。我的车没有玩家模式和胎压监测，这两项只在预览器里看过。有这两项配置的车友要是遇到显示问题，麻烦在 [Issues](https://github.com/huoranxuanyuan/MiOS-NTM-Aemeath/issues) 里带上车型、MiOS 版本和照片。

## 切档和变身

P、A、E 档是平时的爱弥斯。E 切到 C 换上机甲，再切到 F 就是隧者。我把游戏里的两句台词做成了横幅，切档时从屏幕中间一闪而过。

| E → C · 星辉浮海，灼尽虚无！ | C → F · 此夜，星海澈明！ |
| :---: | :---: |
| ![机甲形态切换横幅](previews/record-shift.png) | ![隧者形态切换横幅](previews/armor-shift.png) |

| 星海唱片 · F 档 | 隧者装甲 · F 档 |
| :---: | :---: |
| ![唱片里的隧者](previews/record-exo.png) | ![隧者正脸特写](previews/armor-exo.png) |

## 开机和充电

开机时推车，片头会继续播，下面能看到档位、车速和电量。

| 停着开机 | 边推车边开机 |
| :---: | :---: |
| ![星海唱片开机画面](previews/boot.png) | ![隧者装甲开机时显示移车信息](previews/boot-walk.png) |

开着仪表在 P 档充电，左边会出现充电环。拨一下滚轮就能照常用菜单，停一会儿充电环会回来。关机充电时，能否看到整屏动画取决于固件有没有调用主题的待机充电页。

| P 档充电 | 待机充电 |
| :---: | :---: |
| ![驻车充电环和菜单](previews/charge-park.png) | ![飞行雪绒与充电光环](previews/charge.png) |

## 怎么用

1. 先看仪表上的 MiOS 版本，按页首说明下载对应的 `.ntm` 文件。原厂系统不能直接导入。
2. 如果正在用旧版爱弥斯，先切回内置主题。上传新文件不会自动替换正在使用的旧版。
3. 打开 miosflasher 的「主题管理」，导入并启用。到「仪表设置」里的「外部主题管理」可以核对名称和版本号。

页面图片由主题预览器渲染。档位、指示灯和轮胎数据以车辆配置及固件上报为准，安装主题不会给车辆增加硬件功能。

---

仅限个人测试使用，不允许进行商用。

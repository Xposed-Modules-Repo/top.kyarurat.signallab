# 信号台 · SignalLab

想在家里复现办公室的定位问题？可以在办公室存一份环境快照，回家后只给测试应用回放。也可以让两个应用读到不同的位置，直接在手机上看它们各自收到了什么。

[下载 APK](https://github.com/Xposed-Modules-Repo/top.kyarurat.signallab/releases/latest) · [使用说明和源码](https://github.com/kyarurat/SignalLab) · [反馈问题](https://github.com/kyarurat/SignalLab/issues/new/choose)

## 第一次用

需要 **Android 11 或更高版本**，以及支持 **libxposed API 102** 的 LSPosed。已在 LSPosed 2.2.1 上测试。

1. 安装信号台。在 LSPosed 里启用模块，只勾选你要测试的应用。想先试一下，可以装[信号探针](https://github.com/kyarurat/SignalProbe/releases/latest)，只勾选它。
2. 打开信号台，点「刷新作用域」。强行停止刚勾选的应用，再重新打开。测试应用需要的位置、蓝牙等权限要单独授予。
3. 在「卫星定位」里手填 WGS84 经纬度，点「保存共享配置」。等测试应用再次请求定位，就能对照「原始值」和「应用收到」。

**作用域里的普通应用默认共用一套设置。** 只想改一个应用时，先选「编辑对象」，再保存独立定位或绑定快照。「切换查看」只改变面板显示的读数。想回到共享配置，点「恢复跟随」。

## 能测什么

- **定位**可以固定在一点，也可以在圆内随机选一点停住，或在设定半径内缓慢移动。Android 12 及以上可开启「无定位时使用模拟位置」，为部分系统定位接口补发位置。
- **WLAN 和蓝牙**可以手填热点名称、设备地址和信号强度。修改应用读到的热点名称，手机仍连着原来的网络。
- **环境快照**最多存 10 份。可以只回放其中几项，比如周边热点和基站。运营商、网络类型、计费状态、本机 IP 等高级项需要单独勾选。DNS、路由和公网 IP 只供查看。

手填坐标、随机偏移和平滑漂移都不需要高德 Key。想用高德辅助定位或地图选点，请[自行编译签名](https://github.com/kyarurat/SignalLab#从源码安装)，用包名和自己的签名证书 SHA-1 申请高德 Android Key，再在手机「定位设置」里填写。发布版不含作者的 Key。

## English

SignalLab lets you set a location for each app in LSPosed's scope and replay saved Wi-Fi, Bluetooth LE, cell tower and network readings. Apps share one profile by default. To try it out, enable the module for [SignalProbe](https://github.com/kyarurat/SignalProbe/releases/latest) only, refresh the scope in SignalLab and restart SignalProbe.

Requires Android 11 or later and an LSPosed build supporting libxposed API 102. Manual coordinates and drift simulation work without a map key.

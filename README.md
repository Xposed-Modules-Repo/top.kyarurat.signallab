# 信号台 SignalLab · Android 模拟定位与环境回放

**信号台是一个支持按应用模拟定位的 LSPosed 模块。** 同一台手机上，可以让 App A 读到北京的坐标，让 App B 读到杭州的坐标。没在 LSPosed 作用域里勾选的应用仍然使用系统定位。

做虚拟定位测试时，可以手填经纬度，在地图上选点，或让坐标在选定地点周围 5 米内缓慢移动。还可以把办公室的坐标、Wi-Fi 热点、蓝牙设备、基站和网络信息存成一份环境快照，回家后挑几项回放。

[下载 APK](https://github.com/Xposed-Modules-Repo/top.kyarurat.signallab/releases/latest) · [使用说明和源码](https://github.com/kyarurat/SignalLab) · [反馈问题](https://github.com/kyarurat/SignalLab/issues/new/choose)

## 第一次用

需要 **Android 11 或更高版本**，以及支持 **libxposed API 102** 的 LSPosed。已在 LSPosed 2.2.1 上测试。

想确认模拟定位有没有生效，可以先把[信号探针](https://github.com/kyarurat/SignalProbe/releases/latest)读到的位置从上海改到北京。这个例子在室内就能试，不需要高德 Key。

1. 安装信号台和信号探针。在 LSPosed 里启用信号台，先只勾选「信号探针」。
2. 打开信号台，点「刷新作用域」。如果探针已经开过，强行停止后再打开。
3. 在探针里点「启动固定样本自检」。GPS 一栏的原始坐标是 `lat=31.230400 lon=121.473700`。
4. 回到信号台，确认「编辑对象」是「共享配置」。打开「卫星定位」，点「编辑定位参数」，选择「固定位置」，填入纬度 `39.900000`、经度 `116.400000`，点「保存共享配置」。
5. 切回探针，看看 GPS 一栏是否变成 `lat=39.900000 lon=116.400000`。要测实际定位回调，先点「退出自检，恢复实测」，再给探针授予定位权限。

**作用域里的普通应用默认共用一套设置。** 只想改一个应用时，先选「编辑对象」，再保存独立定位或绑定快照。「切换查看」只改变面板显示的读数。想回到共享配置，点「恢复跟随」。

## 每次都要先开信号台吗？

**用 v0.4.0 且框架支持远程偏好时，信号台不用挂后台。** 安装或升级后，先打开一次信号台。等首页显示「启动配置已同步」，再彻底关闭并重开勾选的应用。以后直接打开测试应用就行。

改了设置、调整了作用域或重新安装了测试应用，记得等同步完成再关面板。框架会保存启用的坐标和选中的快照数据，请只勾选可信的测试应用。详见[启动配置与隐私说明](https://github.com/kyarurat/SignalLab#直接启动测试应用)。

## 能测什么

- **模拟定位**支持固定位置、随机偏移和平滑漂移，手填坐标使用 WGS84。室内一直收不到 GPS 信号时，Android 12 及以上可以开启「无定位时使用模拟位置」，为部分系统定位接口补发位置。测试应用仍需相应权限。
- **WLAN 和蓝牙**可以手填热点名称、设备地址和信号强度。修改应用读到的热点名称，手机仍连着原来的网络。
- **环境快照**最多存 10 份。可以只回放其中几项，比如周边热点和基站。运营商、网络类型、计费状态、本机 IP 等高级项需要单独勾选。DNS、路由和公网 IP 只供查看。

手填坐标、随机偏移和平滑漂移都不需要高德 Key。想用高德辅助定位或地图选点，请[自行编译签名](https://github.com/kyarurat/SignalLab#从源码安装)，用包名和自己的签名证书 SHA-1 申请高德 Android Key，再在手机「定位设置」里填写。发布版不含作者的 Key。

## English

SignalLab is an LSPosed module for per-app mock locations and environment replay. Set a fixed location, simulate GPS drift, or replay saved Wi-Fi, Bluetooth LE, cell tower and network readings. Apps share one profile by default. To try it out, enable the module for [SignalProbe](https://github.com/kyarurat/SignalProbe/releases/latest) only, refresh the scope in SignalLab and restart SignalProbe.

Starting with v0.4.0, frameworks with remote preferences let apps load their saved settings on launch. Open SignalLab once after installing or upgrading and wait for the initial sync. You can then close SignalLab.

Requires Android 11 or later and an LSPosed build supporting libxposed API 102. Manual coordinates and drift simulation work without a map key.

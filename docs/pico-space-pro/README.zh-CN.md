# 适用于 PICO Space Pro 的 Open Brush

[English](README.md) · [上游 Open Brush 源码基线](https://github.com/icosa-foundation/open-brush/tree/3dc499ad392bdb5df13f62d5da2af6b87911b4c1)

这是基于 Unity 绘画应用的社区适配版本，使用 Android OpenXR。在 **Extras → Environment → Passthrough** 中选择透视环境后，头显会将真实房间合成在笔触后方。该功能使用系统透视层，无需读取原始摄像头帧。

## 下载与验证

Release 提供两个 ARM64 APK。Gamma 版（`OpenBrush-SpacePro-OpenXR.apk`）已由测试者在 Space Pro 上确认能启动、能打开透视。测试者也观察到，普通虚拟房间和透视中的虚拟内容都会泛白。Linear 对照版（`OpenBrush-SpacePro-OpenXR-Linear.apk`）针对这一反馈调整了色彩空间，实际观感仍待真机确认。手柄和手势绑定已从源码核对，本次没有新增输入映射。

两个 APK 的包名均为 `foundation.icosa.openbrush`，使用相同的本地 Android 调试签名。两个版本之间可以用 `adb install -r OpenBrush-SpacePro-OpenXR-Linear.apk` 覆盖安装。官方版本的签名可能不同，导致无法覆盖；如需卸载已有版本，请先导出作品。

## 相对上游的修改

- 在 Android OpenXR 构建中显式启用已有的 FB 透视功能和 Unity 合成层，沿用原环境面板和透视预制体。
- 在运行时确认 OpenXR 已启用 `XR_FB_passthrough` 后，再选择对应透视层，同时保留上游的环境混合模式回退路径。
- Linear 修订将 Unity 工程色彩空间从 Gamma 切为 Linear，图形配置同时记录了线性光照强度。这个设置影响整个工程的光照和笔刷观感。头显亮度和摄像头曝光参数均未调整。

上游 [2.32.0 版本](https://github.com/icosa-foundation/open-brush/releases/tag/2.32.0) 的 Pico 包使用 PXR 加载器和 OpenGL ES 3，OpenXR 包使用 Unity OpenXR 加载器。测试者反馈该设备可以启动其中的 OpenXR 包。旧 Pico 包的具体启动失败点尚未取得日志验证。[历史版本构建源码](https://github.com/icosa-foundation/open-brush/blob/2.32.0/Assets/Editor/BuildTiltBrush.cs)

## Windows 构建

安装 Unity **6000.6.0f1**、Android Build Support、OpenJDK、SDK 和 NDK，并在 Gradle 使用的 Android SDK 中安装 Platform 35。在仓库根目录用 PowerShell 执行以下命令。当前分支最新提交构建 Linear 版，上一个透视适配提交构建 Gamma 版。

```powershell
$editor = 'C:\Program Files\Unity\Hub\Editor\6000.6.0f1\Editor\Unity.exe'
& $editor -batchmode -quit -projectPath $PWD.Path -buildTarget Android -logFile "$PWD/build-space-pro.log" -executeMethod BuildTiltBrush.CommandLine -btb-target Android -btb-display OpenXR -btb-out "$PWD/OpenBrush-SpacePro.apk" -btb-il2cpp
```

原项目的作者和许可证信息见[上游说明](../../README.md)、[作者名单](../../AUTHORS)及 [Apache License 2.0](../../LICENSE)。第三方组件保留各自的许可证与声明。

# WindowsInfo

桌面系统信息覆盖层：把 CPU、内存、显卡、磁盘、网络、电池等实时数据直接画在桌面上（Win32 + GDI，无边框、鼠标穿透）。

## 下载

到 [Releases](https://github.com/Roughmale/WindowsInfo/releases/latest) 下载最新的 `WindowsInfo.exe`，双击运行，无需安装。

## 系统要求

- Windows 10 / 11
- 需要管理员权限（读取硬件传感器、注册开机启动）

## 更新

托盘图标右键 → 检查更新。程序从本仓库的 `update.json` 读清单，下载后校验 SHA256 再替换自身并重启。

## 说明

本仓库仅作发布通道（README + update.json），源码不公开。

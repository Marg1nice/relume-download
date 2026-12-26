# Relume · 续光 — 下载

Codex 五小时额度重置后，自动继续你事先排好的任务。Relume 是一个本地优先的 macOS 桌面应用：只有你打开总开关、并且 Codex 自己确认额度恢复后，才会继续已经排好的工作。

**👉 [下载 Relume 2.0.0 · macOS Apple Silicon](https://github.com/Marg1nice/relume-download/releases/latest)**

- 版本：2.0.0
- 系统：macOS 13 或更新
- 芯片：Apple Silicon（arm64）
- 安装包：`Relume-2.0.0-macOS-arm64.zip`
- SHA-256：`f408626f5ee851fb9371caca730ccbe3a81998f108ba3419ebca47d1349347d5`

## 安装

1. 下载 zip 并解压。
2. 把 `Relume.app` 拖到「应用程序」。
3. 首次打开：这个包没有做 Developer ID 签名与 Apple 公证，macOS 会拦截一次。
   - macOS 13–14：按住 Control 点按 Relume → 打开 → 弹窗再点「打开」。
   - macOS 15 及以上：双击一次 Relume 后关闭提示 → 系统设置 → 隐私与安全性 → 底部「仍要打开」。
   - 或者在终端执行：`xattr -dr com.apple.quarantine /Applications/Relume.app`，然后再打开。

如果提示「已损坏，无法打开」，通常是下载隔离属性造成的，用上面任一方式放行即可。

## 运行前提

- 已安装并登录官方 Codex。
- `/usr/bin/python3` 可用。全新 Mac 上它来自 Command Line Tools，先运行 `xcode-select --install`。
- 手机远程控制（可选）需要自行安装并登录 Tailscale；默认关闭，不会开放公网端口。

## 安全与卸载

- 总开关默认关闭、队列为空；Relume 不修改 Codex 程序、不读取登录令牌，也不替你批准权限请求。
- 数据位于 `~/Library/Application Support/Relume/`。
- 卸载：退出 Relume，把应用拖到废纸篓；需要清空数据时再删除上述数据目录。

## 关于本仓库

本仓库只用于公开分发 Relume 的安装包与安装说明。源码位于私有仓库 `Marg1nice/relume`，不在此公开。安装包为本地构建，仅供试用；首次运行需要你在 macOS 安全提示中手动信任。

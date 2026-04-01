# macOS WireGuard 后台无感运行配置指南 (LaunchDaemon 方案)

本指南适用于在 macOS (包含 Apple Silicon 芯片) 上，通过 LaunchDaemon 将 WireGuard 配置为底层服务，实现开机（未登录用户状态下）自动拨号连接内网。

## 前置准备

1. **退出 GUI 客户端**：彻底退出从 App Store 下载的 WireGuard 客户端，并取消勾选任何自动连接选项，防止虚拟网卡冲突。
2. **确认分流配置**：确保配置文件的 `AllowedIPs` 仅包含目标内网网段（例如 `192.168.6.0/24`）。建议删除或注释掉 `DNS` 配置，以防与本地代理软件产生解析冲突。

---

## 步骤 1：安装依赖

使用 Homebrew 安装 WireGuard 命令行工具及最新版 Bash（macOS 自带的 Bash v3.2 版本过低，会导致脚本报错）。

```bash
brew install wireguard-tools bash
```

## 步骤 2：配置 WireGuard 文件

将配置文件放入系统级安全目录，并严格限制读写权限，防止私钥泄露。

### 创建系统级配置目录
sudo mkdir -p /etc/wireguard

### 将 wg0.conf 复制到该目录（假设原文件位于 ~/Downloads）
sudo cp ~/Downloads/wg0.conf /etc/wireguard/wg0.conf

### 修改权限，仅限 root 用户读写
sudo chmod 600 /etc/wireguard/wg0.conf

## 步骤 3：创建 LaunchDaemon 引导文件
创建系统底层服务 plist 文件。
 
 sudo nano /Library/LaunchDaemons/com.wireguard.wg0.plist
填入以下 XML 内容（注意：此配置已针对 Homebrew 路径及 launchd 的子进程回收机制进行了适配优化）：

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "[http://www.apple.com/DTDs/PropertyList-1.0.dtd](http://www.apple.com/DTDs/PropertyList-1.0.dtd)">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.wireguard.wg0</string>
    <key>ProgramArguments</key>
    <array>
        <string>/opt/homebrew/bin/bash</string>
        <string>-c</string>
        <string>export PATH="/opt/homebrew/bin:$PATH"; /opt/homebrew/bin/wg-quick up /etc/wireguard/wg0.conf</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    
    <key>AbandonProcessGroup</key>
    <true/>
    
    <key>StandardOutPath</key>
    <string>/var/log/wireguard-wg0.log</string>
    <key>StandardErrorPath</key>
    <string>/var/log/wireguard-wg0.err</string>
</dict>
</plist>
```
## 步骤 4：设置文件权限与预建日志
修正 plist 权限，并手动创建日志文件以防由于权限限制导致 I/O 报错。
```
# 修正属主与读写权限
sudo chown root:wheel /Library/LaunchDaemons/com.wireguard.wg0.plist
sudo chmod 644 /Library/LaunchDaemons/com.wireguard.wg0.plist

# 预建日志文件
sudo touch /var/log/wireguard-wg0.log /var/log/wireguard-wg0.err
```
## 步骤 5：启动服务
通过 macOS 的 bootstrap 命令将服务加载至系统并启动。
```
sudo launchctl bootstrap system /Library/LaunchDaemons/com.wireguard.wg0.plist
```
## 步骤 6：状态验证与日常维护
无需使用 GUI，后续所有状态管理通过终端命令执行：
- 查看连接状态与流量
  ```
  sudo wg show
  ```
- 检查虚拟网卡是否成功拉起：
  ```
  ifconfig | grep utun
  ```
- 卸载服务（当需要修改 wg0.conf 前必须执行此步）：
  ```
  sudo launchctl bootout system /Library/LaunchDaemons/com.wireguard.wg0.plist
  ```
- 异常情况下的紧急手动关闭网卡命令：
  ```
  sudo PATH="/opt/homebrew/bin:$PATH" /opt/homebrew/bin/wg-quick down /etc/wireguard/wg0.conf
  ```

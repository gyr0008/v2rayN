# v2rayN 隐私版（Privacy Build）

这是 [2dust/v2rayN](https://github.com/2dust/v2rayN) 的隐私加固分支，由 [gyr0008/v2rayN](https://github.com/gyr0008/v2rayN) 维护，分支 `privacy-hardening`。覆盖 Windows 桌面双 UI（WPF 版 `v2rayN.Windows` + Avalonia 版 `v2rayN.Desktop`）。

## 设计目标：只进不出

改动只针对"防止节点信息外泄/被误操作破坏"，**不改变核心代理功能**：

### 保留
- ✅ 剪贴板粘贴导入节点
- ✅ 扫码 / 图片二维码导入
- ✅ 订阅（填一次，节点自动更新）
- ✅ 删除节点
- ✅ 连接/测延迟等日常操作
- ✅ 列表可见：别名、类型、延迟

### 移除
- ❌ 手动新建/编辑节点（双 UI 全部移除）
- ❌ 分享二维码、导出节点链接、`Ctrl+C` 分享热键
- ❌ 服务器地址和端口列（防止明文泄露）
- ❌ 备份/恢复（含 WebDAV）
- ❌ 完整配置模板（full config）

所有手术点在源码中带 `Privacy build:` 注释，方便与上游 diff 对照。

## 安装

到 [Releases](../../releases) 下载对应压缩包，解压即用（免安装，含运行时）：

| 文件 | 适用设备 |
|---|---|
| `v2rayN-x64.zip` | 普通 Windows 电脑（推荐） |
| `v2rayN-arm64.zip` | Surface 等 ARM 架构 Windows |

## 日常使用

1. 使用者拿到**订阅链接**（由管理员提供）或**节点分享链接**
2. 主界面 → 导入（剪贴板 / 扫码 / 图片），或填入订阅
3. 选中节点 → 启动

节点配置被锁死无法查看明文地址端口，也无法导出分享——这是特性不是 bug。

## 维护者须知

- **升级上游**：同步 `2dust/v2rayN` master → `privacy-hardening` 分支，`Privacy build:` 注释作为合并冲突解决依据
- **CI 构建**：GitHub Actions `build-windows.yml` 开箱即用；发版走 Releases，标签建议 `v<版本>-privacy.<序号>` 递增
- **上游审查**：上游任何"新增分享/导出功能"都应默认拒绝合入本分支

## 许可

沿用上游 v2rayN 的许可协议。本项目仅供私人使用。

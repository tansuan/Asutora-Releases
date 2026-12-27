<p align="center">
  <img src="assets/asutora.svg" width="120" alt="Asutora · 星径">
</p>
<h1 align="center">Asutora</h1>
<p align="center">轻巧、即刻、随手可用的 Windows 桌面工具。<br>
Lightweight utilities, always one shortcut away.</p>
<p align="center">
  <a href="https://github.com/tansuan/Asutora-Releases/releases/latest"><strong>下载最新版 / Download latest</strong></a>
  · <a href="https://github.com/tansuan/Asutora-Releases/releases">更新记录 / Releases</a>
  · <a href="https://github.com/tansuan/Asutora-Releases/issues">问题反馈 / Feedback</a>
</p>

## 功能 / Features

- **一键跨屏**：全局快捷键将当前窗口移至下一显示器。
- **快捷计算**：全局快捷键唤起表达式计算器，支持加减乘除、括号、百分比、复制结果及全角字符归一化。
- **系统托盘**：可配置快捷键、开机自启动、日志浏览与导出。
- **在线更新**：从「关于 Asutora」手动检查新版本，经签名和校验后下载安装并重新启动。

Asutora 使用原生 Windows 界面，无需安装额外运行时。应用数据留在本机；不记录计算输入、窗口标题或剪贴板内容。

## 下载与安装 / Download & install

| 平台 | 下载方式 |
| --- | --- |
| Windows x64 | 打开 [最新版 Releases](https://github.com/tansuan/Asutora-Releases/releases/latest)，选择标明 Setup 的 `.exe` 安装包。 |

1. 首次安装可选择安装目录，默认位于用户目录下的 `Programs\Asutora`。请选用有写入权限的目录。
2. 运行后，Asutora 驻留系统托盘；在托盘菜单选择「设置」即可修改快捷键。
3. 已安装的用户无需重新下载安装包：托盘 →「关于 Asutora」→「检查版本更新」→「下载并更新」。更新沿用原安装目录和设置。

安装包尚未使用 Windows Authenticode 发布者证书；Windows 或受管理设备可能显示安全提示。请遵守设备安全策略。

## 发布资产 / Release assets

自 v1.3.4 起，下载文件使用版本号与平台标识：

| 文件类型 | 用途 |
| --- | --- |
| `AsutoraSetup-v<版本>-windows-x64.exe` | **首次安装** / Installer |
| `Asutora-v<版本>-windows-x64.exe` | 在线更新使用的程序文件 / Update executable |
| `manifest.json` | 签名版本清单 / Signed update manifest |
| `SHA256SUMS.txt` | 下载文件完整性校验 / File checksums |

早期版本沿用原文件名，历史下载链接保持不变。GitHub 自动生成的 Source code 压缩包仅含此发布仓库的公开说明与品牌资源，不是安装程序。

## 更新安全 / Update integrity

应用通过 HTTPS 获取版本清单，验证 Ed25519 签名，再检查程序文件的大小与 SHA-256；检查失败时拒绝安装。更新替换程序保留旧版备份，并在启动失败时尝试回滚。更新由用户主动触发，不在后台定期下载。

> 本仓库用于发布 Windows 编译产物及相关文档，不包含应用源代码或发布签名私钥。

## 问题反馈 / Feedback

如遇问题，请记录应用版本、Windows 版本、复现步骤及托盘菜单「日志」中的相关片段。提交前请检查并移除不宜公开的信息。

[历次发布与变更记录](https://github.com/tansuan/Asutora-Releases/releases)

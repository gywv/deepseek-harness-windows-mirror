# DeepSeek Harness 桌面版 Windows 安装包镜像

这是用户 `gywv` 维护的**非官方下载镜像**，仅用于保存和分发 DeepSeek 官方发布的 Windows x64 桌面安装包。归档内的 `.exe` 未经修改。

## 当前版本

- 版本：`0.3.0-rc.4`（官方 stable 更新通道）
- 平台：Windows x64
- 官方发布日期：2026-12-17T12:00:43.452Z
- 校验时间：2026-12-21
- 官网：https://www.deepseek.com/harness/
- 官方更新源：https://download.deepseek.com/dsh-desk/feeds/win-x64/stable.yml
- 官方安装包：https://download.deepseek.com/dsh-desk/bin/win-x64/stable/deepseek-harness-0.3.0-rc.4-win-x64.exe

## 下载

请从本仓库的 Releases 下载 `deepseek-harness-0.3.0-rc.4-win-x64.7z`。压缩包内只有官方安装程序 `deepseek-harness-0.3.0-rc.4-win-x64.exe`。

## 校验

发布前已确认：

- 安装包大小与官方 `stable.yml` 一致：`312770288` 字节。
- 安装包 SHA-512（Base64）与官方 `stable.yml` 完全一致。
- Windows Authenticode 数字签名为有效，签名主体为 `Hangzhou DeepSeek Artificial Intelligence Co., Ltd.`。
- 7z 完整性测试通过；重新解压后的安装包 SHA-256 与原安装包一致。

SHA-256 见 [SHA256SUMS.txt](SHA256SUMS.txt)。PowerShell 校验示例：

```powershell
Get-FileHash -Algorithm SHA256 .\deepseek-harness-0.3.0-rc.4-win-x64.7z
Get-FileHash -Algorithm SHA256 .\deepseek-harness-0.3.0-rc.4-win-x64.exe
```

如需长期使用，建议同时保留官方源链接作为备用。

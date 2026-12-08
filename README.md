# EAI Tutor Study

用于本地实验的 Windows 免安装版本。本仓库只提供公开 Release 和使用说明，不包含研究源码、参与者数据或模型密钥。

## 下载与启动

1. 打开 [最新 Release](https://github.com/LineaRf/EAI-Tutor-Study/releases/latest)。
2. 下载文件名类似 `EAI-Tutor-Study-v1.0.0-Windows-x64.zip` 的运行包，不要下载 GitHub 自动生成的 Source code。
3. 将 ZIP **完整解压**到可写文件夹。
4. 双击 `Start-Study.bat`，按提示输入本机被试数字编号。
5. 浏览器会自动打开实验页面。实验数据仅保存在本机程序目录的 `data` 文件夹中。

## 系统要求

- Windows 10/11 64 位。
- 无需安装 Python、Node.js 或其他开发工具；运行包已包含依赖和语音/人脸模型。
- 使用摄像头和麦克风时，需要允许 Windows 和浏览器访问相应设备。

## 更新检查

每次运行 `Start-Study.bat` 都会先查询本仓库的最新 Release。发现新版时会打开下载页，但仍允许当前版本继续启动；不会自动覆盖程序或实验数据。网络检查失败也不会阻止当前版本运行。

请把新版解压到新文件夹，不要直接覆盖仍在使用的旧实验目录。

## 校验下载

每个 Release 同时提供 `.sha256` 文件。Windows PowerShell 可运行：

```powershell
Get-FileHash .\EAI-Tutor-Study-v1.0.0-Windows-x64.zip -Algorithm SHA256
```

输出应与 `.sha256` 文件中的哈希一致。

## 数据与正式实验配置

更新检查只查询公开版本号，不上传实验数据。请勿公开分享 `data` 文件夹、参与者编号对应关系或 `harness/llm.env`。

未配置外部模型密钥时使用离线教学模型。正式实验需要研究者按包内 `使用说明.txt` 单独配置密钥；公开 Release 不包含任何密钥。

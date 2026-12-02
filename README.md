# Phase Memory 安装包下载

此公开仓库用于分发已验收的 Linux 安装包。无需登录 GitHub 即可下载。

在 [Release 页面](https://github.com/913540120/phase-memory-distribution/releases/tag/v0.2.0-opencode1.2.27-linux-20261202) 下载 **phase-memory-linux-x64-offline-20261201.zip** 和 **SHA256SUMS**。
GitHub 自动显示的 Source code ZIP/TAR 只包含仓库文件，不能代替离线安装包。

```sh
curl -fL --retry 3 -o phase-memory-linux-x64-offline-20261201.zip https://github.com/913540120/phase-memory-distribution/releases/download/v0.2.0-opencode1.2.27-linux-20261202/phase-memory-linux-x64-offline-20261201.zip
curl -fL --retry 3 -o SHA256SUMS https://github.com/913540120/phase-memory-distribution/releases/download/v0.2.0-opencode1.2.27-linux-20261202/SHA256SUMS
sha256sum -c SHA256SUMS
unzip phase-memory-linux-x64-offline-20261201.zip
cd linux-installer-2026-12-01
sha256sum -c SHA256SUMS
mkdir installer
tar -xzf phase-memory-opencode-1.2.27-linux-x64.tar.gz -C installer
python3 installer/install.py --prefix "$HOME/phase-memory-v1" --profile hybrid --assets "$PWD/assets" --offline
```

也可直接用浏览器从 Release 页面的 Assets 下载，无需登录。压缩包内保留完整 assets/ 目录及详细安装指南，无需另下载模型。
目标为 Linux x86_64/glibc/Python 3.12，官方 OpenCode 1.2.27、Bun 1.4.4。CPU 环境，无需 GPU。
内含 E5 embedding、BGE reranker、离线运行依赖、阶段记忆插件、批量提取 CLI 和文档。
API 密钥与用户经验库不在包中；需自行提供环境内的 V1 OpenCode 配置和 auth.json。
公司 CodeAgent fork 及其他系统 ABI 需要独立验收。真实试跑的阶段漏报、一次格式失败后重试记录保留在包内验收报告。

模型来源（固定版本）：
- [Xenova/multilingual-e5-small](https://huggingface.co/Xenova/multilingual-e5-small/tree/761b726dd34fb83930e26aab4e9ac3899aa1fa78)
- [BAAI/bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3/tree/953dc6f6f85a1b2dbfca4c34a2796e7dde08d41e)

传输 ZIP SHA256：`e2b50510d203c6b983d3a815561a794695f35a6c36017a6ca55b325bfe882f0e`。内部原安装包、模型及依赖的校验值保持不变。

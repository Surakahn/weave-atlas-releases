# Weave Atlas v0.2.0

把链接织成可检索、可协作的知识资产 —— 独立 Windows 桌面产品官网与安装包发布页。

- **在线官网（GitHub Pages）**：https://surakahn.github.io/weave-atlas-releases/
- **安装包直链下载（zip，免登录）**：https://github.com/Surakahn/weave-atlas-releases/releases/download/v0.2.0/weave-atlas-0.2.0-windows-x64.zip
- **校验文件 SHA256SUMS.txt**：https://github.com/Surakahn/weave-atlas-releases/releases/download/v0.2.0/SHA256SUMS.txt
- **Release 页面**：https://github.com/Surakahn/weave-atlas-releases/releases/tag/v0.2.0

## 安装与运行
1. 下载 `weave-atlas-0.2.0-windows-x64.zip`（40,846,496 字节，约 38.95 MB），解压到任意目录。
2. 校验 SHA-256：`afe0e55afb3389e7ef7393cceeadd5e0787b38bb8aa68ce4732257254a7eb093`。
3. 在 PowerShell 中进入解压后的 `WeaveAtlas` 目录运行 `install.ps1`（安装到当前用户目录并创建桌面快捷方式），或直接运行 `start-server.ps1 -NoBridge` 纯本地零弹窗模式使用。
4. 浏览器打开启动后显示的本地地址即可使用链接转文件、知识库、权限协作与检索。

## 说明
本仓库仅用于分发已构建的 Windows 独立安装包、官网页面与真实产品截图，不包含项目源码。图床默认仅本地保存或可选 GitHub 开源图床/PicGo/Cloudflare 图床，不使用 co6.click。

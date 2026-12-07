# Account-Level AI Collaboration Guide (AGENTS.md)

本账号（`xxb26553663-star`）下的项目主要由维护者通过 AI 编程助手进行日常开发、维护与发布。

## 账号下现有公开仓库

1. **`xxb26553663-star/remote-bridge-hub`**：Windows 硬件语音与按键桥接项目（小米遥控器 2 Pro / T1 遥控器 / 汉王 V60 语音笔三套独立安装包）。仓库内已有详细的 `AGENTS.md` 与 `scripts/check-public-boundary.ps1` 边界检查脚本，修改前必读。
2. **`xxb26553663-star/realesrgan-dragdrop-zh`**：基于 Real-ESRGAN-ncnn-vulkan 的 Windows 中文路径拖拽图片超分便携工具（MIT 协议，上游引擎按 SHA-256 初始化下载，不将预训练模型权重或用户图片提交进 Git）。
3. **`xxb26553663-star/xxb26553663-star`**：GitHub 个人主页特殊仓库（`README.md` 直接展示在 `https://github.com/xxb26553663-star` 首页）。新增或归档公开项目时，请同步更新本仓库的 `README.md` 项目导航表。

## 通用维护准则

- **保持对外页面整洁**：完成修改并通过 CI 检查后及时合并 PR、清理临时分支，不留废弃草稿分支或无用测试文件。
- **严格保护隐私与版权边界**：绝不向公开仓库提交真实硬件 MAC 地址、本机个人目录绝对路径、密钥凭据、客户数据或未经许可的二进制/图片资源。
- **文档通俗易懂**：`README.md` 与 `Release` 说明优先照顾不懂代码的普通 Windows 用户，把下载入口和使用步骤写清楚。

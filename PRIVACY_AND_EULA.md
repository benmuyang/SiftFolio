# 档觅 SiftFolio 隐私政策与最终用户许可协议（Privacy Policy & EULA）

> 生效版本：v0.3.1 · 更新日期：2026-12-23 · 适用平台：Windows 10 / Windows 11 桌面端
> 授权范围：**个人非商业免费使用；禁止未经书面授权的商业使用、转售、反编译或二次打包分发**（详见 [LICENSE](./LICENSE)）。

---

## 一、隐私政策（Privacy Policy）

### 1. 默认纯本地离线处理
档觅 SiftFolio 默认完全在您的本地 Windows 计算机上运行：
- 图像 OCR 识别调用系统内置的 Windows WinRT OCR 引擎；
- PDF、OFD、Office（`.docx` / `.xlsx` / `.pptx`）与纯文本解析、全文索引（SQLite FTS5）、文件归档事务日志、重复文件查重与回收站清理、PDF 工具箱与敏感信息打码均在本机完成；
- 本应用数据默认仅保存在当前 Windows 用户的本地应用数据目录（`%LOCALAPPDATA%\SiftFolio\`），开发者不运营任何云端文档存储服务器，不收集遥测、账号信息或您的任何文件内容。

### 2. 可选 AI 语义增强的数据流说明（默认关闭）
- **本机 Ollama 模式**：开启后仅向您指定的本机回环地址（如 `http://127.0.0.1:11434`）发送文档文本摘要，数据不离开本机。
- **自带 API Key（OpenAI 兼容接口）模式**：仅在您**主动开启开关并点击测试或“AI 精修”按钮**时，应用才会通过加密 `https://` 连接向您自行配置的第三方接口地址发送文档文本摘要（截断至最多 1,800 字符，不上传原始文件或图片）。您填写的 API Key 通过 Windows DPAPI（`CryptProtectData`）加密保存在当前用户本机配置文件中，开发者无法获取。第三方模型服务的数据处理政策由您所选服务商自行负责。

### 3. 您的控制权与数据清除
- 您可随时在「隐私与引擎」查看本地数据库路径，或直接删除 `%LOCALAPPDATA%\SiftFolio\` 彻底清除全部本地索引与日志；
- 您可随时在「撤销时光机」将已归档或已隔离的文件一键无损还原至原始路径；重复清道夫「一键清理」的文件均移入 Windows 系统回收站，可随时从桌面回收站恢复。

---

## 二、最终用户许可协议与重要免责声明（EULA & Disclaimers）

1. **个人非商业免费许可**：本软件为闭源专有免费软件，仅授权个人用户在自有 Windows 设备上非商业免费使用。未经作者书面许可，禁止商业使用、企业/机构批量部署、转售、二次分发或逆向反编译（完整条款见 [LICENSE](./LICENSE)）。
2. **财务与报销辅助声明**：本软件提供的电子发票识别、金额汇总、跨月重复报销预警及报销粘贴单生成功能**仅为本地辅助效率工具，非国家税务机关官方发票查验服务，亦不替代专业财务/税务合规审核**。请您在提交报销或税务申报前自行核对原始票据与金额。
3. **敏感信息打码免责声明**：敏感信息自动识别依赖本地 OCR 与规则匹配，受图片清晰度、字体、遮挡及排版影响，**可能存在漏检或误检**。本软件永不修改原始图片，但您有义务在导出与对外分享前逐项人工复核所有敏感区域；因未人工复核导致的信息泄露，开发者不承担赔偿责任。
4. **聊天大文件隔离与第三方商标声明**：本软件「聊天大文件隔离」为独立第三方本地文件整理功能，**与腾讯公司（微信/企业微信/QQ）、钉钉、飞书或任何其他即时通讯软件厂商无任何开发、授权、赞助或背书关系；相关商标归各自权利人所有**。该功能仅执行可撤回的原子隔离移动、不主动删除文件；但移出目录后聊天窗口内的“打开文件”快捷引用将失效。请务必在完全退出相关聊天客户端后使用，并自行做好重要工作证据备份；因第三方客户端升级数据结构或用户自行删除隔离区造成的文件不可恢复，开发者不承担赔偿责任。
5. **责任限制**：在适用法律允许的最大范围内，本软件按“现状（AS IS）”提供，开发者不对因数据丢失、利润损失、业务中断或间接损失承担超过您为本软件实际支付费用金额的赔偿责任。

---

## English Summary (Privacy Policy & EULA)

- **Personal Non-Commercial Freeware**: SiftFolio is closed-source proprietary freeware licensed solely for personal, non-commercial use. Commercial use, corporate deployment, resale, redistribution, and reverse engineering are prohibited without written authorization (see [LICENSE](./LICENSE)).
- **Local-First by Default**: SiftFolio processes OCR, document parsing, FTS5 search, duplicate sweeping, PDF tools, redaction, and atomic file organization exclusively on your Windows PC under `%LOCALAPPDATA%\SiftFolio\`. The developer collects no telemetry and hosts no user document servers.
- **Optional External AI (Disabled by Default)**: Only when explicitly enabled and triggered by you will SiftFolio send a truncated text snippet (max 1,800 characters) to your configured local Ollama instance or HTTPS OpenAI-compatible endpoint. API keys are encrypted locally using Windows DPAPI.
- **Auxiliary Tool Disclaimers**:
  - Expense tracking, duplicate-claim warnings, and reimbursement cover sheets are local productivity aids and do **not** constitute official tax authority invoice verification or accounting certification.
  - Automatic PII redaction may miss or misclassify items; you **must** manually verify every exported image before sharing. Original source images are never overwritten.
  - Chat Storage Cleaner is an independent third-party utility with **no affiliation, sponsorship, or endorsement** from Tencent (WeChat/WeCom/QQ), DingTalk, Feishu/Lark, or any messaging vendor. Always fully exit the messaging client before quarantining files.

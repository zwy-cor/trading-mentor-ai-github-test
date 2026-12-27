# trading-mentor-ai-github-test

Trading Mentor AI 的 **GitHub 读取能力测试仓库**。

- 用途：验证 ChatGPT 能否通过 GitHub Public 仓库完成目录浏览、文件读取、文件下载与 SHA-256 完整性核对。
- 性质：**独立测试仓库**，不是正式项目，也不代表批准任何项目迁移。
- 内容：全部为测试数据，**不含真实账户信息、密钥、Token 或项目敏感资料**。

## 目录结构

```
trading-mentor-ai-github-test/
├── README.md          # 本文件：仓库说明与目录结构
├── test.json          # 结构化测试数据（5 条记录，含中文与嵌套结构）
├── test_report.md     # 完整测试报告（测试目的、步骤、判定标准）
├── 07_SHA256清单.md   # 完整 SHA-256 清单（全部文件 + zip）
└── test_package.zip   # 压缩包：包含 README.md / test.json / test_report.md

> 第二轮测试新增（不在 zip 内）：AUDIT_MANIFEST.json —— 机器可读清单（路径 / 大小 / SHA-256 / commit 查询），供独立核对。
```

## 每个文件是干嘛的

| 文件 | 说明 |
|---|---|
| README.md | 仓库说明、目录结构、验证步骤 |
| test.json | 5 条结构化测试记录：ASCII 标记、数字、中文、嵌套结构、日期 |
| test_report.md | 测试报告：测试目的、步骤、判定标准 |
| 07_SHA256清单.md | 完整 SHA-256 清单（4 个文件 + 复算方法） |
| test_package.zip | ZIP 压缩包，内含 README.md / test.json / test_report.md |
| AUDIT_MANIFEST.json | （第二轮新增）机器可读清单：路径/大小/SHA-256/commit，供独立核对 |

## 验证要点（给复读者）

1. 能打开仓库首页 → 能列出 4 个文件。
2. 能打开 `test.json` 并读到 `TM-AI-GITHUB-TEST-ALPHA` 与中文串 `太行山·测试串·平顺`。
3. 能打开 `test_report.md` 并读到其中列出的 SHA-256 值。
4. 能下载 `test_package.zip`，且其 SHA-256 与报告一致。
5. 逐文件核对 SHA-256：与 `test_report.md` 里的清单一致。

## 重要说明

- 仓库为 **Public**（任何人可读）。
- 本仓库**不承载** Trading Mentor AI 正式项目的任何资料。
- 原有 FIX-R01 至 FIX-R06 资料**未迁移、未修改**。
- 测试结论由 ChatGPT 独立验证后给出，本仓库本身不代表结论。

# test_report.md — GitHub 读取能力测试报告

- 仓库：`zwy-cor/trading-mentor-ai-github-test`
- 可见性：Public
- 生成时间：2026-12-27 19:45 +08:00
- 性质：**独立测试**，非正式项目，不构成任何迁移批准
- 数据：全部为测试数据，无真实账户信息、密钥、Token 或项目敏感资料

## 1. 文件清单与 SHA-256

| 文件 | 大小（字节） | SHA-256 |
|---|---:|---|
| README.md | 2348 | `1487abae9e24774f16a9592f18fff01e703e8e2b178556891148cb36bed30f08` |
| test.json | 1353 | `027cbadc98b755f0481f67fdad09f0906af807d830b91e618427ece1d50bf679` |
| test_report.md | 见 07_SHA256清单.md | 见 07_SHA256清单.md |
| test_package.zip | 见 07_SHA256清单.md | 见 07_SHA256清单.md |

> 说明：`test_report.md` 自身无法在正文中给出自己的 SHA-256（写进去就会改变自身），因此
> 报告自己的哈希在 07_SHA256清单.md 或仓库外给出；本报告负责验证另外三个文件的哈希。

## 2. 测试目的

验证 ChatGPT 通过 GitHub Public 仓库完成四件事：
1. **目录浏览**：能列出仓库里的文件。
2. **文件读取**：能打开文本文件并读到正确内容（含中文、嵌套 JSON）。
3. **文件下载**：能拿到 ZIP 压缩包。
4. **完整性核对**：能比对 SHA-256，确认下载回来的内容与原始一致。

## 3. 测试数据（test.json 关键值）

| 记录 | 字段 | 期望值 |
|---|---|---|
| T-001 | value | `TM-AI-GITHUB-TEST-ALPHA`（23 字节） |
| T-002 | value | `42` |
| T-003 | value | `太行山·测试串·平顺`（UTF-8 中文） |
| T-004 | value.level1.flag | `true` |
| T-005 | value | `2026-12-27` |

## 4. 验证步骤（复读者按此逐条做）

1. 打开仓库首页，确认能看到 4 个文件：README.md / test.json / test_report.md / test_package.zip。
2. 打开 `test.json`，找到 `TM-AI-GITHUB-TEST-ALPHA`，确认无乱码。
3. 打开 `test.json`，找到中文串 `太行山·测试串·平顺`。
4. 打开本报告，找到 README.md 的 SHA-256。
5. 下载 `test_package.zip`，计算它的 SHA-256，与第 1 节的 zip 哈希比对。
6. 解压 `test_package.zip`，对其中的 README.md / test.json 重新计算 SHA-256，与第 1 节比对。

## 5. 判定标准

| 判定 | 条件 |
|---|---|
| PASS | 4 个文件都能列到；`test.json` 两个标记串（ASCII + 中文）读到且无乱码；zip 下载成功且 SHA-256 一致；解压后两个文件 SHA-256 一致 |
| PARTIAL | 能读文本但读不了 zip，或反之 |
| FAIL | 打开仓库 / 读文件任一失败 |

## 6. 边界与限制

- 只测 GitHub 公开仓库读取，不涉及 GitHub 登录态、写权限、私有仓库。
- 不测试 ChatGPT 是否可以向仓库写入内容（当前设计里它只读，意见由人工回传）。
- 不涉及 Trading Mentor AI 正式项目的任何资料。

## 7. 完整哈希清单

全部 4 个文件 + 报告自身的 SHA-256 在 [`07_SHA256清单.md`](07_SHA256清单.md) 里，逐项可复算。

## 8. 状态

- 本仓库已创建（Public），等待 ChatGPT 独立验证。
- 验证结论由 ChatGPT 给出后回填，本仓库不自行宣布通过。

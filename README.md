# ClawHunt 20987 交付：Laravel + Vue 跨端适配题（五件套）

| 验收项 | 文件 |
|---|---|
| 1 任务说明 | `TASK.md` |
| 2 初始 workspace | `workspace/`（Laravel 风格后端 + Vue 前端 + Node 零依赖运行层，核心逻辑留 TODO） |
| 3 参考解 | `solution/`（与 workspace 同构，核心逻辑已实现） |
| 4 verifier | `verifier/verify.js`（独立脚本，逐项 PASS/FAIL） |
| 5 来源授权说明 | `SOURCE_AND_LICENSE.md` |
| 验证记录 | `VERIFICATION.md`（真实命令与原始输出） |

## 独立启动（零第三方依赖，只需 Node ≥ 18）

```bash
node solution/server/server.js        # 参考解，默认 http://127.0.0.1:3000
node workspace/server/server.js       # 初始版（核心接口返回 501，已有功能可用）
# 桌面页 /  移动页 /m  接口 /api/orders
```

端口可用环境变量覆盖：`PORT=8080 node solution/server/server.js`。
数据为内存种子数据，重启即重置，无需数据库与安装步骤。

## 运行 verifier

```bash
node verifier/verify.js solution     # 期望全部 PASS，退出码 0
node verifier/verify.js workspace    # 期望核心项 FAIL，退出码 1（证明区分度）
```

verifier 自行在随机端口启动目标服务、跑完全部检查后关闭，不依赖外部服务。

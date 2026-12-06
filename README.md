# RetroFutureModALL · 安全补丁

对 [CanoeStudioOfficial/RetroFutureModALL](https://github.com/CanoeStudioOfficial/RetroFutureModALL) 的静态安全审查与最小修复补丁。

## 内容

| 文件 | 说明 |
| --- | --- |
| `SECURITY-REPORT.md` | 完整报告：问题、影响、触发条件、修复建议 |
| `patches/0001-sign-click-command-permission.patch` | 告示牌点击命令权限绕过的最小修复 |

## 问题摘要

告示牌背面文本的 `clickEvent: run_command` 在服务端执行时，使用了一个硬编码 `permLevel <= 2` 的 `ICommandSender`，导致**任何玩家右键点击告示牌都能执行等级 2 命令**（`/give` `/tp` `/setblock` `/fill` 等），与真实 OP 状态无关。

## 应用补丁

在仓库根目录：

```bash
git apply patches/0001-sign-click-command-permission.patch
```

补丁只改一行权限判断：

```diff
-                return permLevel <= 2;
+                return player.canUseCommand(permLevel, commandName);
```

## 说明

- 本仓库**不是**上游的 fork，只存放补丁与报告
- 未向上游提交 Issue，按需求仅在此公开
- 审查为静态阅读，**未本地构建**
- 上游为 MIT 许可，本补丁与报告同样以 MIT 提供

## 免责声明

补丁按现状提供，未经过完整回归测试。应用到生产环境前请自行构建与验证。
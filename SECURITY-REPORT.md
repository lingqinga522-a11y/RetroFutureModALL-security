# RetroFutureModALL 静态安全审查报告

- 目标仓库：`CanoeStudioOfficial/RetroFutureModALL`（MIT）
- 审查方式：源码静态阅读（未构建、未运行、未向上游提交 Issue）
- 审查范围：`modules/` 下 2819 个 Java 文件中的网络消息、命令执行、文件读写、反射与打包逻辑
- 结论：发现 **1 个高危权限问题**，另有若干加固建议

---

## 1. 告示牌背面点击事件可绕过权限执行命令

**严重性**：高
**类型**：CWE-863 权限校验不当 / CWE-269 权限管理不当
**位置**：

- `modules/retrofuturetrailsandtales/src/main/java/com/canoestudio/retrofuturetrailsandtales/sign/SignEditing.java:140`

### 问题代码

```java
public boolean canUseCommand(int permLevel, String commandName) {
    return permLevel <= 2;   // 硬编码
}
```

这里构造的 `ICommandSender` 用于执行告示牌背面文本里的 `clickEvent: run_command`：

```java
// SignEditing.runCommands
for (ITextComponent line : SignSides.lines(sign, false)) {
    ClickEvent click = line.getStyle().getClickEvent();
    if (click != null && click.getAction() == ClickEvent.Action.RUN_COMMAND) {
        player.getServer().getCommandManager().executeCommand(sender, click.getValue());
    }
}
```

### 为什么是问题

`canUseCommand` 是命令系统的权限闸门。原实现无条件对 `permLevel <= 2` 返回 `true`，等于**任何玩家都临时拥有等级 2 权限**，与玩家真实的 OP 状态无关。等级 2 覆盖的命令包括但不限于：

`/give` `/tp` `/setblock` `/fill` `/clone` `/summon` `/gamemode` `/effect` `/enchant` `/time` `/weather` `/kill` `/xp`

### 触发条件

1. 世界中存在背面文本带 `clickEvent` 的告示牌。
   - 由地图作者、`/setblock`、或带 NBT 的结构放置；
   - `SignData` 的背面文本以 JSON 文本组件持久化（`SignData.read` 使用 `ITextComponent.Serializer.jsonToComponent`），因此可以携带 `clickEvent`。
2. 任意玩家右键点击该告示牌（`SignInteraction.onRightClickBlock` → `SignEditing.runCommands`，服务端侧执行）。

### 影响

非 OP 玩家可通过点击告示牌执行等级 2 命令，构成权限提升。在纯净服/冒险地图场景下尤其危险；若服务器装有允许玩家编辑告示牌 NBT 的插件，则可稳定复现。

### 修复

把硬编码判断改为玩家真实权限：

```java
public boolean canUseCommand(int permLevel, String commandName) {
    return player.canUseCommand(permLevel, commandName);
}
```

补丁见 `patches/0001-sign-click-command-permission.patch`。

### 更强硬的方案（可选）

如果服务器不需要「告示牌点击执行命令」这一功能，建议直接跳过背面命令执行：

```java
if (click != null && click.getAction() == ClickEvent.Action.RUN_COMMAND) {
    continue;   // 或仅在 player.canUseCommand(2, "sign") 时执行
}
```

---

## 2. 其他观察（未定性为漏洞，建议关注）

### 2.1 `SignData` 中存在同样的硬编码权限判断

`modules/retrofuturetrailsandtales/src/main/java/com/canoestudio/retrofuturetrailsandtales/sign/SignData.java:109`

```java
public boolean canUseCommand(int permLevel, String commandName) {
    return permLevel <= 2;
}
```

该发送者只用于 `TextComponentUtils.processComponent`（解析 `@p`、计分板等选择器），**不直接执行命令**，因此不构成本报告的权限提升。但同样的硬编码模式建议一并收敛，避免以后被复用到命令执行路径。

### 2.2 `LocateChecks.Sender.canUseCommand` 恒返回 `true`

`modules/retrofuturecore/.../locate/LocateChecks.java:156`

该发送者用于 `LocateChecks.run(server, world, at, command)`，而 `run` 会执行传入的任意命令字符串。目前仓库内未发现把外部输入直接传进 `run` 的调用点，属于**潜在**风险：一旦后续有人把玩家参数拼进 `command`，就是命令注入。建议在 `run` 内部加白名单或改签名只接受结构化参数。

### 2.3 构建脚本与 CI

`.github/workflows/deploy.yml` 仅在推送形如 `1.2.3` 的 tag 时触发，使用 `gradlew buildAllMods`，未发现拉取外部脚本或向第三方回传数据的行为。

---

## 3. 未覆盖的部分

本次为**纯静态阅读**，以下内容没有验证：

- 实际编译与运行行为
- 依赖库（Gradle 插件、映射、第三方 mod）自身的漏洞
- 客户端渲染/资源文件
- 运行时网络模糊测试

如需，可在隔离环境做一次构建与最小复现，但本次按约定未构建。
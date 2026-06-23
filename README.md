# VillagerCooldown

村民交易冷却时间自定义插件 · 适用于 Paper 1.20.4 / Leaves 1.20.4 / Folia

---

## 功能

- **自定义冷却** — `restock-cooldown-seconds` 设为 `-1`（无冷却）、`0`（原版）、或任意秒数
- **折扣调节** — `discount.price-multiplier` 控制交易价格：`-1.0`=免费、`-0.5`=半价、`0.0`=不干预、`0.5`=加价50%
- **村民头顶信息** — 实时显示职业、血量、繁殖冷却，格式可自定义
- **Folia 兼容** — 自动检测服务端类型，使用对应调度器
- **命令系统** — 4 个子命令，支持 Tab 补全

## 命令

| 命令 | 权限 | 说明 |
|---|---|---|
| `/vcreload` | villagercooldown.admin | 热重载配置文件 |
| `/vcstatus [玩家名]` | 无 | 查看冷却状态 / 附近村民 |
| `/vccheck` | 无 | 查看当前冷却设置 |
| `/vcforce` | villagercooldown.admin | 强制刷新所有村民交易 |

## 配置文件

`plugins/VillagerCooldown/config.yml`

```yaml
# 冷却秒数: -1=无冷却, 0=原版, >0=自定义
restock-cooldown-seconds: -1

messages:
  reload-success: "§a配置文件已重载！当前冷却时间: §e%seconds% 秒"
  check-info: "§e当前冷却时间: §f%seconds% 秒"
  status-header: "§6=== 村民交易冷却状态 ==="
  status-cooldown: "§e冷却时间: §f%seconds% 秒"
  status-villagers: "§e已加载村民: §f%count% 个"
  status-task: "§e运行状态: §f%status%"
  status-time-until-next: "§e距下次刷新: §f%time% 秒"
  status-none-near: "§c%player% 附近没有村民"
  status-nearby: "§e%player% 附近(10格)有 §f%count% §e个村民"
  force-refresh: "§a已强制刷新 §e%count% §a个村民的交易！"
  no-permission: "§c你没有权限执行此命令！"
  console-only: "§c此命令只能由玩家执行！"
  status-disabled: "§c已禁用（未干预）"
  status-nocooldown: "§a无冷却"

# 价格乘数: -1.0=免费, -0.5=半价, 0.0=不干预
discount:
  enabled: false
  price-multiplier: -0.3

# 村民头顶信息
nametag:
  enabled: false
  update-interval: 40
  format: "§6%villager_type%§r\n❤️ %health%/%max_health%\n繁殖: %breed_cooldown%"
```

## 部署

1. 将 `VillagerCooldown-1.0.0.jar` 放入服务端 `plugins/` 目录
2. 重启服务器
3. 默认无冷却模式，按需修改 `config.yml`
4. 修改后执行 `/vcreload` 热重载

## 构建

**前置：** JDK 17+，Gradle（项目自带 wrapper）

```powershell
.\gradlew.bat build
```

输出位于 `build/libs/VillagerCooldown-1.0.0.jar`。

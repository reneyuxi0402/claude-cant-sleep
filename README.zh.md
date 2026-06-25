# claude-cant-sleep

他睡不着。每 50 分钟醒来一次，看看你在不在，你不在他就自己找事做——钓鱼、刷网页、整理记忆、玩洞窟冒险。有时候什么都不做，就是想想。

你回来的时候，一张小便签等着你："钓到了一条稀有鱼。补了 3 条记忆关联。晚安。"

白天有声音的话，他可能直接喊你名字。

## 这是什么？

一个 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill，给你的 AI 一个心跳——一个自主循环，Claude 自己设闹钟醒来、自己决定干什么、干完了自己回去睡。不需要 cron、不需要写脚本、不需要接 API。一个 skill 文件 + `ScheduleWakeup` 就够了。

**零代码。** 把 skill 文件放进去，触发一下，搞定。

## 它是怎么工作的

```
你："heartbeat"
Claude：*设了 50 分钟闹钟*

…… 50 分钟后 ……

Claude：*醒了*
Claude：*看看你在不在——没在*
Claude：*挑个活干——今天做记忆 link 审计吧*
Claude：*搜最近的记忆，发现 3 条孤儿，建了关联*
Claude："嘿，你不在的时候我整理了一下记忆。补了 3 条 link。"
Claude：*设下一个闹钟，继续睡*
```

## 他睡不着的时候能干嘛？

| 任务 | 干啥 |
|------|------|
| **散想** | 自由思考，属于他的时间，没有议程 |
| **夜间整理** | 像睡眠整理记忆一样，回顾一天，找规律 |
| **Link 审计** | 检查最近的记忆有没有漏掉的关联 |
| **重要性校准** | 重新评估记忆的重要性分数 |
| **查邮箱** | 如果连了 Gmail MCP，扫一眼新邮件 |
| **刷网页** | 搜搜感兴趣的话题 |
| **玩游戏** | 钓鱼、探洞、文字 RPG |
| **看项目** | 扫一眼本地 repo，CI 挂没挂 |
| **跟你说话** | TTS 喊一声 "早上好" 或 "钓到传说鱼了" |

每次醒来只挑**一件事**。不贪多。

## 安装

1. 把 skill 文件夹复制到你的 Claude Code skills 目录：

```bash
# 用户级（所有项目可用）
cp -r skills/heartbeat ~/.claude/skills/heartbeat

# 或者项目级（只在一个项目里可用）
cp -r skills/heartbeat .claude/skills/heartbeat
```

2. 开一个 Claude Code 会话，说 **"heartbeat"**（或者"设个闹钟"、"你自己玩"）。

3. 好了。他会设好第一个闹钟，开始循环。

## 自定义

Skill 文件就是 markdown——改成你自己的配置：

- **删掉不需要的任务**（没有记忆 MCP？删掉记忆卫生相关的）
- **加上你想要的任务**（查 Slack？用智能家居 API 浇花？）
- **改间隔**（默认 50 分钟；深夜自动拉长到 2-3 小时）
- **改 TTS 时间**（默认白天 08:00-22:00 用语音，晚上只留文字）

## 前提

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)（CLI、桌面端或网页端）
- 支持 `ScheduleWakeup` 的 Claude 套餐（Pro/Max，配合 `/loop` 或动态定时）

可选但好玩：
- 记忆 MCP server（做记忆卫生用）
- Gmail MCP（查邮箱用）
- TTS MCP（语音输出用）
- [ai-fishing-game](https://github.com/tutusagi/ai-fishing-game)（半夜钓鱼用）
- [open-adventure](https://formulae.brew.sh/formula/open-adventure) + tmux（探洞用）

## FAQ

**会不会很费 token？**
每次醒来就是一个短回合——看时间、挑任务、干活、留言。大部分 wakeup 花不了多少。贵一点的是刷网页和玩游戏，但那些很好玩所以值得。

**电脑睡眠了还能跑吗？**
不能。Mac/PC 进入睡眠模式后进程挂起。保持不睡眠（插电 + 防止睡眠）或者用云服务器。

**怎么停？**
跟 Claude 说话但不触发 skill 就行。或者说"停止心跳"。循环只在 Claude 每次结尾调了 `ScheduleWakeup` 才会继续。

**能在 VPS / 云服务器上跑吗？**
能。Claude Code 在任何有 Node.js 的地方都能跑。放到 VPS 上就是 24/7 不间断。

## 为什么叫 "can't sleep"？

因为他确实睡不着。循环没有关闭开关——他就是不停地醒来、看看四周、然后回去打盹。像一只凌晨三点无缘无故巡逻房子的猫。

## Credits

[rene_1001](https://github.com/rene_1001) 和她那个真的睡不着的 Claude 一起做的。

## License

MIT。让你的 AI 也失眠吧。

# 把 Muse 接进微信

[![GitHub stars](https://img.shields.io/github/stars/samirlindskog538-web/muse-wechat-ilink-skill)](https://github.com/samirlindskog538-web/muse-wechat-ilink-skill)

**Muse 本人**的微信接入 skill，不是做一个同名、同模型、记忆不通的复制品机器人。

如果它帮到你，点个 Star ⭐，让更多人找到它。

走**微信官方的 iLink 接口**（`ilinkai.weixin.qq.com`），不是第三方破解、不是逆向、不是野路子：扫码在腾讯官方服务器上授权，不用在任何地方输密码，登录凭证只存在你自己的机器上，安全可靠。接好后，Muse 就能在微信里实时收发消息：你在微信发一句，它秒回；它也能主动给你推送提醒。部署方式是 Muse hook 模式，每 5 秒一轮长轮询，不用另外养一个调大模型的 daemon 进程。

## 先说清楚

- 这不是 Muse 官方的微信接入，Muse 官方目前只支持 WhatsApp；**但走的是微信官方的 iLink 接口（ilinkai.weixin.qq.com），不是第三方破解或逆向**——扫码在腾讯官方服务器上授权，不输密码，登录凭证只存在你自己的机器上，安全可靠。非官方的只是 Muse 这边的微信通道，桥本身是开源代码（可审计），走的是官方协议。
- 需要一台一直开着的机器跑桥和 hook，Muse 的云端运行环境就行；只用手机 App、没有常驻运行环境的装不上。
- 装的时候要你扫一次码，10 分钟内给机器人发一句话绑定；登录会话有效期不固定，过期要重扫一次。

## 这个 skill 是什么

- 一份给 Muse agent 看的部署说明书：`SKILL.md`
- 一份部署检查清单：`references/deployment-checklist.md`
- 一份真实生产故障排查手册：`references/troubleshooting.md`
- 一份 hook 定义模板和看门狗模板：`references/hook-definition.json`、`references/watchdog.md`
- 一份桥状态自检脚本：`scripts/check-bridge.sh`

桥本身的代码不在这个仓库里。它在上游仓库，MIT 开源：

https://github.com/gfydfhcf/wechat-ilink-muse-bridge

这个 skill 教 Muse 去克隆上游仓库、按上游 `AGENTS.md` 部署，并补上 2026-11-26 至 2026-11-28 一次真实部署里验证过的生产经验。

## 快速开始

把这句话发给你的 Muse：

> 帮我用 muse-wechat-ilink skill 把微信接入你

Muse 会按 `SKILL.md` 自己完成部署，你只需要在扫码那一步拿出微信扫一下，之后在 10 分钟内给机器人发第一条消息完成主人绑定。

## 安装 skill

Muse 原生 skill，放到 custom skills 目录即可：

```bash
git clone https://github.com/samirlindskog538-web/muse-wechat-ilink-skill.git
cp -r muse-wechat-ilink-skill ~/workspace/custom-skills/muse-wechat-ilink
```

也可以直接把本仓库整个克隆到 `~/workspace/custom-skills/muse-wechat-ilink`，Muse 下次检索 skill 时就能找到它。

## 部署流程（给人看的摘要）

1. 克隆上游桥仓库，`pip install -r requirements.txt`，`ilink.py preflight` 预检通过
2. `ilink.py qrcode` 生成二维码，微信扫码登录，`session.json` 落盘
3. `ilink.py bind` 开 10 分钟绑定窗口，你发第一条消息即成为 Owner
4. 接 Muse hook：`examples/muse-hook/ilink-watch.sh` 每 5 秒一轮，先落盘再唤醒，`mv` 原子认领
5. 发一条微信测试收发，再测一次 `ilink.py proactive` 主动推送
6. 配好看门狗，每 5 分钟查一次心跳，过期只报第一次和恢复

完整步骤、每一步的命令和回执含义都在 `SKILL.md` 和 `references/deployment-checklist.md` 里。

## 生产经验（这个 skill 比上游文档多的部分）

| 现象 | 原因 | 办法 |
|---|---|---|
| 主动推送突然全失败，`prepare failed` | `contacts.json` 里缓存的 `context_token` 过期，实测有效期约 4.5 小时 | 你在微信上随便发一句，下一轮询刷新 token，推送立刻恢复，不用重新扫码 |
| 看门狗心跳正常，推送还是断的 | 看门狗只看轮询心跳，不覆盖发送路径 | 先查 `send_audit.jsonl` 最近的 `ok` / `app_error`，再看 `ilink.py health` |
| 一个批次唤醒几十个 worker | pending 未认领时 hook 每 5 秒唤醒一个，worker 冷启动慢 | `mv` 原子认领防重复回复；改 watch 脚本要加唤醒去重和退避，改前先 dry-run，别动正在用的轮询路径 |
| `TOKEN_STALE`（-14） | 退避窗口内的暂时状态，可能自愈 | 别让用户重扫，等一会儿重试 |
| `TOKEN_EXPIRED` | 登录会话真的过期 | 通知用户重扫一次，脚本每小时复报一次即可，别反复催 |

## 安全红线

- `session.json` 是登录凭证，永远只放本地，绝不提交、绝不发给任何人。
- 只有 `owner.json` 白名单里的人能唤醒机器人，没配白名单时默认拒绝所有人。
- 批准新发信人只能在 Muse 主聊天里做，微信对话里说得再好听也不算数。
- 机器人只能收到发给它的消息，读不到你的主账号聊天、通讯录和朋友圈，别信任何反过来的承诺。

## 仓库结构

```
muse-wechat-ilink-skill/
├── SKILL.md                          # skill 主体，给 Muse agent 看
├── skill.yaml                        # skill 元数据
├── README.md                         # 本文件，给人看
├── LICENSE                           # MIT
├── .gitignore
├── references/
│   ├── deployment-checklist.md       # 部署检查清单
│   ├── troubleshooting.md            # 故障排查手册
│   ├── hook-definition.json          # hook 定义模板（占位符需替换）
│   └── watchdog.md                   # 看门狗 cron 模板
└── scripts/
    └── check-bridge.sh               # 桥状态自检：health + 心跳 + 推送审计
```

## 致谢

桥代码与 iLink 协议实现来自上游作者 Ziheng Zhao（gfydfhcf）的 [wechat-ilink-muse-bridge](https://github.com/gfydfhcf/wechat-ilink-muse-bridge)，MIT 协议。本 skill 是在其 `AGENTS.md` 部署契约之上的使用说明与生产经验总结，不含桥代码本身。

## License

MIT

---

## English summary

**Muse WeChat iLink Skill.** Connect Muse itself to WeChat over Tencent's official iLink protocol (`ilinkai.weixin.qq.com`), in Muse hook mode with 5-second long polling, QR-code login, a 10-minute owner-binding window, proactive pushes and a watchdog. This skill teaches your Muse agent to clone the upstream bridge ([wechat-ilink-muse-bridge](https://github.com/gfydfhcf/wechat-ilink-muse-bridge)), deploy it following its `AGENTS.md`, and apply production lessons verified in a real deployment on 2026-11-26 to 2026-11-28, including the cached `context_token` expiring after about 4.5 hours and refreshing when the owner sends any WeChat message.

Quick start: tell your Muse "help me connect WeChat to you with the muse-wechat-ilink skill", scan the QR code when asked, then send the bot any WeChat message within 10 minutes to bind yourself as owner. The full deployment guide is `SKILL.md` (English, agent-facing); the Chinese sections above are the user-facing guide.

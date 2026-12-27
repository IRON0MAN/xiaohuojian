# Clash / Mihomo 分流规则

这两个文件各自包含完整的 `rules:` 段。按私人订阅链接中的路径选择文件，两个版本独立维护。

| 链接路径 | 规则 | 分流方式 |
| --- | --- | --- |
| `/original/…` | [rules.yaml](rules.yaml) | ChatGPT 和 Telegram 优先 UQIDC，故障时切换到 YUNYOO |
| `/yunyoo/…` | [rules-yunyoo.yaml](rules-yunyoo.yaml) | OpenAI（含 ChatGPT、API、Sora）和 Telegram 优先 YUNYOO，故障时切换到 UQIDC |

YUNYOO 定向版的代理流量只使用以下两个已有的自动切换组。直连和拒绝规则保持独立。

- `🌍 海外优先 UQIDC` 按 UQIDC → YUNYOO 的顺序选择。
- `🔎 Google与Claude优先 YUNYOO` 按 YUNYOO → UQIDC 的顺序选择。OpenAI 和 Telegram 复用这个组，与 Google、Claude 共用相同的优先顺序。

OpenAI 和 Telegram 的目标规则先于通用进程规则匹配。Codex 连接 OpenAI 时优先使用 YUNYOO，其他命中 Codex 进程规则的连接仍优先使用 UQIDC。

## 改名或移动文件

支持自动查找的在线入口版 Worker 会按首行注释识别版本。原样版保留 `# clash-profile: original`，YUNYOO 版保留 `# clash-profile: yunyoo`。只改文件名或移动目录时，不用改私人订阅链接。旧版离线助手生成的 Worker 只认固定路径，需先升级一次。

- 文件保留在本仓库的 `main` 分支，使用 `.yaml`、`.yml`、`.txt` 或 `.list`，内容仍是 YAML。新建文件替换旧文件时也要保留标记，每个版本只保留一份。
- Worker 优先检查当前路径的标记。文件不存在或标记不匹配时，通过 GitHub 目录树查找新位置。此仓库适合小规模使用，候选文件上限 36 个，每个不超过 512 KiB。若 GitHub API 限流或缓存尚未刷新，请稍后重试。
- 改名后请同步修改上表的文档链接。文档链接不参与 Worker 的查找。

## 修改规则

1. 编辑所用版本的 YAML，按匹配优先级排列。Mihomo 自上而下匹配，具体规则应放在通用规则之前。保留末尾的单条 `MATCH`。
2. 保留第一行的版本注释和后面的 `rules:`，每条规则写成一行 `- 类型,条件,策略`，注释单独占行。策略可选 `DIRECT`、`REJECT`、`🌍 海外优先 UQIDC`、`🔎 Google与Claude优先 YUNYOO`。
3. 提交到 `main` 后，在客户端更新对应的**远程配置订阅**。GitHub Raw 可能缓存几分钟。更新节点列表不会刷新主配置。

例如，将某域名和它的子域名设为优先使用 YUNYOO，可以在更宽泛的规则之前加入下面这行。

```yaml
- DOMAIN-SUFFIX,example.com,🔎 Google与Claude优先 YUNYOO
```

## 配置来源

使用对接本目录的 Cloudflare Worker 时，Worker 验证私人链接后从 GitHub Raw 读取对应规则，拼接私有的基础配置。仅修改这里的分流规则无需重新部署 Worker。GitHub 文件不含节点、订阅地址和策略组定义，不能单独作为完整订阅导入。

此仓库公开。请勿提交上游订阅、完整私人链接、部署助手、密钥或含这些内容的日志。小火箭继续使用根目录的 `shadowrocket_ios_full.conf`。

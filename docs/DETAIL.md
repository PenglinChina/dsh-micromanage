# Micromanage · DSH 插件

Micromanage 把「需求是否足够清楚」变成一个**有状态、可校验、可拦截**的过程：AI 动手之前，先把任务问到账本关闭；账本没关，写操作被拒绝。本仓库是 `micromanage` 的 **DSH-only 变体**：只提供 DeepSeek Harness 插件，不含其他宿主适配。

## 它做什么

插件分三层工作：

1. **技能层**：激活时把 `skills/micromanage/SKILL.md` 注册进 `ctx.skills`。会话里出现 `micromanage` 技能，模型按需加载提问协议。
2. **门禁层（默认开）**：监听 `tools/pre-execute`，对写类工具（`write` / `edit` / `apply_patch` / `str_replace_editor` / `multiedit` / `notebookedit`）跑 `mm check --gate`；账本没关就返回 `deny`，并把「还差什么」和三个选项一起交给模型。
3. **反馈层**：监听 `tools/post-execute`。写入发生时账本仍未关，说明绕过了拦截，把阻塞项推回上下文；自动放行（`auto` / `graded`）且关键域被判「不适用」时，每个任务推一次提示，要求模型向你说明。

账本在项目内 `.micromanage/`，默认跟代码一起进 git，可 review、可追溯。

## 用法

```bash
mm init "<目标>" --type ui-change|feature|project|data|integration|unknown
mm evidence add <路径> "<看到的事实>"
mm terrain set <领域> answered|assumed|na --note "..."
mm ask <领域> "<问题>" --impact high     # 一次只问一个
mm answer <uid> "<用户的回答>"
mm check                                 # 0 = 账本关闭，2 = 还有阻塞
mm render                                # 三段式设计文档
mm confirm                               # 摆出三选一（不签字）
mm confirm --choose 1|2|3                # 真终端记 user；agent 必须 --attest agent
```

- 政策阶梯：`strict`（默认，每次签字）/ `graded`（只有高风险决定签字）/ `auto`（只留账）。签字时选 2 或 3 从**下一个任务**起生效。
- `mm override --reason "<理由>"` 可以跳过门禁，但会留痕，`mm status` 和渲染文档都会显示。
- `mm stats` 把归档 + 当前账本聚合成数字，用来判断它到底有没有用。

## 配置

在本 profile 的 `cordis.patch.yml` 里覆盖本插件的行即可（patch 会整体替换 `config`，要写全）：

```yaml
- id: micromanage
  name: dsh-micromanage
  config:
    gate: true
```

| 字段 | 默认 | 含义 |
|---|---|---|
| `gate` | `true` | 账本没关时是否拦截写类工具 |

## 诚实边界

- **只拦工具层的写操作。** 用 bash 直接写文件会漏；DSH 侧有 post-execute 提示，但那只是提示。
- **证明不了需求语义上清楚。** 账本可以填满但不理解——R5 让证据指向真实文件，陌生读者复核和签字兜底。
- **没有活动任务时不拦。** 否则随手改一行都要先立项，工具会被卸载；协议负责在真任务上先 `mm init`。
- **引擎故障时 fail-open + 大声报错**，不 fail-closed——门禁不能因为自己的 bug 把用户锁死。
- 签字通道不是安全边界：PTY 可以伪造，它只是把「伪造用户签字」降级成「明着代签」。

## 安装

在 DSH 的 **Plugins** 页选 **Add plugin**，指向本目录；或用 `plugin_manager` 的 `install_bundle`（target 为本目录绝对路径）。`cordis.patch.yml` 声明 bundle 行，`gate: true` 是默认。

## 验证状态

- DSH 实机实测过：插件安装启用、真实会话里的门禁拒绝 / 账本关闭后放行 / post-execute 提示 / 技能注入。
- `node tests/run.mjs`：判据、状态机、CLI、DSH 适配器契约全部通过。

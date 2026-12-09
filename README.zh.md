# Mini Claude

[English](README.md) | 中文

<p>
  <img alt="Windows 10 和 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-3b82c4?style=flat-square">
  <img alt="Python 3.11 或更新，只用标准库" src="https://img.shields.io/badge/Python-3.11%2B%2C%20no%20packages-3a9f6b?style=flat-square">
  <img alt="通过 Claude Code 对话" src="https://img.shields.io/badge/talks%20through-Claude%20Code-d97757?style=flat-square">
  <a href="LICENSE"><img alt="MIT 许可" src="https://img.shields.io/badge/license-MIT-7a7870?style=flat-square"></a>
</p>

一个住在你桌面上的像素小 Claude。它会飘来飘去、攀爬你的窗口、弹钢琴、钓鱼，还能通过 Claude Code 和 Claude 真正对话。

<p>
<img src="docs/actions/laptop-45.png" width="150"> <img src="docs/actions/piano-45.png" width="150"> <img src="docs/actions/fishing.png" width="150"> <img src="docs/actions/read-side.png" width="150"> <img src="docs/actions/mood-love.png" width="150">
</p>

这是一个非官方的粉丝项目，并非由 Anthropic 制作或认可。「Claude」是 Anthropic 的商标。

- **它会做的所有事**，附图：见 [ACTIONS.md](ACTIONS.md)（英文）。

## 需要什么

- Windows 10 或 11。
- Python 3.11 或更新版本，带 Tkinter（python.org 的标准安装程序自带）。在 Python 3.12 上测试过。
- 已安装并登录的 Claude Code（`claude` 命令）。在终端里运行一次 `claude` 即可登录。
- 不需要其他包。

## 启动

1. 下载这个文件夹。
2. 双击 `pet.pyw`，或运行 `pythonw pet.pyw`。
3. 它会出现在屏幕右下角，跟你打招呼。

- **登录时自动启动（可选）：**见 [START-AT-SIGN-IN.md](START-AT-SIGN-IN.md)（英文）。
- **关闭它：**右键 →「Bye」，或输入 `/exit`。

## 怎么用

- **聊天：**双击小宠物，它下方会浮出一个光标。输入后按 Enter。点别处或按 Esc 关闭。用 Haiku 时回复只要 1–3 秒：打开聊天时 Claude Code 就在后台启动了，按 Enter 时已经准备好。Opus 和 Sonnet 会稍慢一些。
- **长回复：**点击气泡查看下一部分。
- **摸摸它：**点击它。它只是偶尔有反应，算是个小惊喜。
- **移动它：**拖动它。
- **菜单：**右键点击它。可以改变大小、状态、自由飘浮或在边缘玩耍、开启游戏模式等等。
- **命令：**输入 `/` 会浮出建议。Tab 或 Enter 选中，方向键移动。消息以 `#` 开头，就是让它记住一件事。

| 命令 | 作用 |
|---|---|
| `/model` | 换脑子：opus（默认）、sonnet、haiku、fable |
| `/effort` | auto、low、medium、high、xhigh、max |
| `/fast` | 快速模式开关，仅限 Opus（账号需开通额外用量） |
| `/clear`（`/new`） | 新对话；旧的保留，可用 `/resume` 找回 |
| `/resume` | 从最近 10 个对话中选一个 |
| `/rewind`（`/undo`） | 撤回上一轮对话 |
| `/compact` | 把对话压缩成一段简短摘要 |
| `/btw` | 顺便问一句，不存进对话 |
| `/copy` | 复制最后一条回复 |
| `/export` | 把对话存成 `exports/` 里的 .md 文件 |
| `/memory` | 查看笔记；`/memory clear` 清空；`# 内容` 添加一条 |
| `/workspace` | 选择大 Claude 在 `/update` 时读取的笔记文件夹 |
| `/update` | 让大 Claude 更新小宠物对你的了解 |
| `/context` | 每条消息附带了哪些内容 |
| `/usage`（`/cost`） | 回复次数、平均等待时间、按标价折算的价值 |
| `/status` | 模型、effort、快速模式、精力、被摸次数 |
| `/doctor` | 检查与 Claude Code 的连接 |
| `/state` | 预览 Lively、Calm 或 Sleepy 状态约 5 分钟 |
| `/play`、`/float` | 在窗口边缘玩耍，或自由飘浮 |
| `/lines` | 开关「攀爬应用内的线条」 |
| `/game` | 游戏模式：用键盘控制它 |
| `/still`、`/wander` | 待在原地，或四处走动 |
| `/say`、`/pet`、`/hum`、`/dance`、`/sleep`、`/wake` | 小宠物的日常 |
| `/help`、`/exit`（`/bye`） | 帮助；关闭小宠物 |

## 让它了解你

程序本身不包含任何个人信息。小宠物对你的了解都在 `pet.pyw` 旁边的 `pet-memory.md` 里：你的名字、一些笔记、倒数的日子、要说的话、想法，以及对你常用应用的反应。有两种方式生成这个文件。

- **让大 Claude 来写（推荐）。**
  1. 输入 `/workspace`，选一个放着关于你的笔记的文件夹，比如你平时和 Claude Code 一起用的文件夹。
  2. 输入 `/update`。Claude Code 会在那个文件夹里以只读工具（Read、Glob、Grep）运行，读你的笔记，写出记忆文件。旧版本保留为 `pet-memory.previous.md`。
  - 文件超过 2 天时，它每天会自动更新一次。
- **自己写。**把 `pet-memory.example.md` 复制为 `pet-memory.md` 再编辑。

文件一有变化，小宠物就会重新读取。一行中 `<!--` 之后的文字是隐藏笔记，小宠物永远不会说出来。

## 隐私：哪些内容会离开你的电脑

- **聊天时发给 Claude（通过 Claude Code）：**你的消息、最近 12 行对话、对话摘要、你的 `#` 笔记，以及 `pet-memory.md` 里的笔记和日期。
- **使用 `/update` 时发送：**大 Claude 会读你用 `/workspace` 选中的文件夹里的文件，所以它读到的内容会发给 Claude。
- **从不发往任何地方：**
  - 屏幕像素。它每秒两次查看自己周围的屏幕，寻找可以攀爬的线条。像素只留在内存里，从不保存。
  - 窗口标题。它查看当前窗口的标题，以便对认识的应用做出反应。
  - 电脑空闲了多久。它据此判断有没有人在。
  - 按键。游戏模式下，只有它自己的窗口获得焦点时才读取键盘。
- **存在你的电脑上：**`state.json`（聊天记录、设置、计数）、`pet-memory.md`，以及 `exports/` 里导出的对话。

## 费用和模型

每条消息就是一次 Claude Code 调用，所以和其他 Claude Code 用法一样，计入你 Claude 套餐的用量。`/model haiku` 或 `/effort low` 能让回复更省。快速模式需要账号开通额外用量，有些模型（比如 Fable）可能需要用量额度。

## 边缘玩耍和飘浮

- **两者自动轮换：**各约 4 分钟，一圈 8 分钟。只在空闲时切换：不在半空、不在攀爬、没睡着、不忙、没被拖着、没在说话。
- **现在就选一个：**右键 →「Float freely」/「Play on edges」，或 `/float` 和 `/play`。你的选择持续约 4 分钟，之后继续轮换。
- **飘浮：**它在屏幕上随处飘荡。
- **边缘玩耍：**
  - 它站在任务栏和窗口露出来的顶边上，沿着走，在它们之间跳。
  - 它会攀爬屏幕两侧、垂到它身边的窗口侧边，以及应用里长长的竖线。它会挂在墙上，然后爬下来或跳下去。
  - 你移动窗口时它会跟着坐「顺风车」；它站的边被盖住、关闭或最大化时，它会掉下去。
  - 它也会站在应用里长长的横线上：表格线、边框、分隔线、图片的边缘。线条消失时（比如你滚动页面）它就掉下去。可以用右键 →「Ignore lines in apps」或 `/lines` 关掉。
  - 你松手时它会掉下来。（Normal 大小下）掉落超过 300 像素会让它晕头转向。

## 游戏模式

右键 →「Game mode」或 `/game` 开始，按 Esc 结束。

| 按键 | 作用 |
|---|---|
| A / D（或 ← →） | 走；走出边缘会掉下去 |
| 双击 A / D 后按住 | 跑，速度翻倍 |
| W / S（或 ↑ ↓） | 靠着墙或竖线时向上或向下爬；爬到顶会踏上台面 |
| 攀爬时按离开墙的方向 A / D | 松手：掉下并朝那个方向移动 |
| 双击 W 后按住 | 加倍速度向上爬 |
| 空格 | 跳；攀爬时从墙上跳开 |
| W + 空格 | 高跳，约两倍高 |
| 按住空格 | 慢慢飘落，最多 2.5 秒 |
| S + 空格 | 穿过脚下的线落下去 |

- 只有它自己的窗口拿到键盘时才会响应，所以在别的应用里打字永远不会让它动。
- 点别处会暂停游戏。点小宠物继续。
- 结束时它保持最后的姿势，仍然朝着最后移动的方向。
- 5 秒没有按键，游戏就会结束，它又自己玩起来。

## 状态：Lively、Calm、Sleepy

它一直按 15 分钟一圈运行：Lively、Calm、Sleepy 各 5 分钟，顺序随机，不会连续两次是同一个状态。剩余时间从不显示。最初的状态取决于一天中的时间，再加一点随机。

| 状态 | 节奏 | 动作间隔 | 喜欢做的事 | 会睡吗？ |
|---|---|---|---|---|
| Lively | 1.35× | 3–8 秒 | 闲逛、蹦跳、攀爬、跳舞、健身、弹钢琴、自拍 | 不会 |
| Calm | 1× | 5–11 秒 | 用笔记本工作、看书、哼歌、思考、钓鱼、喝茶、冥想 | 不会 |
| Sleepy | 0.8× | 8–18 秒 | 打哈欠、喝茶、看星星、坐着、冥想 | 会，独自待 90 秒后；常常半睡半醒 |

- **预览一个状态：**右键 →「State: …」，或 `/state`。它立刻切换约 5 分钟，之后继续原来的循环。
- `/sleep` 是在任何状态下打个 2 到 4 分钟的小盹。

## 角度

- **五个视角：**正面、45°、侧面（90°）、背面四分之三和背面。朝左是镜像。它一次只转一步。
- **移动、攀爬、掉落和被拖动**时总是正面。
- **整个场景一起转：**用笔记本工作、看书和弹钢琴都作为完整场景来画，有正面、45°（笔记本放在旁边的小桌上，钢琴在旁边、琴键向后延伸）和侧面三种。
- **静止或飘浮时没有侧面：**这时最多转 45°。侧面只出现在活动场景或跳舞转圈里。
- **小小的生命迹象：**它会呼吸，偶尔连眨两下眼，四处看看，还会望向你的光标。
- 每个活动的更多细节见 [ACTIONS.md](ACTIONS.md)（英文）。

## 没人在的时候

2 分钟没有键盘或鼠标输入后，它会每隔几分钟在原地不动和自己闲逛之间切换。你回来后，会恢复你自己的选择（「Stay still」或「Wander」）。

## 文件

| 文件 | 是什么 |
|---|---|
| `pet.pyw` | 整个程序 |
| `ACTIONS.md`、`docs/actions/` | 它会做的所有事的概览，附图 |
| `pet-memory.example.md` | 「小宠物对你的了解」的模板 |
| `START-AT-SIGN-IN.md` | 如何在登录 Windows 时启动它 |
| `AGENTS.md` | 给编程 Agent 的配置和结构说明 |
| `state.json` | 首次运行时生成：聊天记录、设置、计数。只留在你的电脑上 |
| `pet-memory.md`、`pet-memory.previous.md` | 它对你的了解，以及上次更新前的版本 |
| `exports/` | 用 `/export` 保存的对话 |

## 常见问题

- **它不回答：**输入 `/doctor`。检查 `claude` 在终端里能否运行，以及是否已登录。
- **「I can't find Claude Code」：**安装 Claude Code，或确认 `claude` 在 PATH 中（它也会在 `~\.local\bin` 里找）。
- **有东西挡住了它：**它每秒都会把自己放回其他置顶应用的上层。只有开始菜单、Windows 弹窗和全屏游戏还能挡住它。
- **快速模式自己关掉了：**你的账号需要开通额外用量才能使用快速模式。
- **它站在一条不是真线条的东西上：**开着「应用内线条」时，它可能把图片或视频的边缘当成线条。这也是乐趣的一部分；不喜欢的话用 `/lines` 关掉。

## 许可

MIT，见 [LICENSE](LICENSE)。

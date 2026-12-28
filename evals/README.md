# evals —— 横向测评产物

这里放的是**模型评测的原始产出**：同一提示词丢给多个模型，各自跑出来的成品，原样存档，用来对比。

和 `knowledge/` 分开的原因：那边是"搞明白了什么"（结论、命令、机制），这边是"某个模型做出来什么"（产物本身）。产物不解释、不修改、不互相修好。

## 结构

```
evals/<任务名>/<model-slug>.html
```

- 一个提示词 = 一个子文件夹，名字用任务主题（`pelican-bike`），小写连字符。
- 一个模型 = 一个文件，文件名就是**实际产出模型**的 slug，通常与它所在分支名 `<任务名>/<model-slug>` 的后半段一致。分支名不一定可信（有分支叫 `fusion-xxx`、产物其实是 DeepSeek 的），对不上就以会话库查到的为准。
- 同一任务下想换提示词（比如"加动画版"），另开子文件夹，别覆盖旧文件。

## 怎么收录

每个模型在自己的工作树里跑完后，只把最终产物按上面的命名拷进对应子文件夹，**不要合并各模型的答卷**，也不要替它改代码。分支和工作树按 `AGENTS.md` 的流程清掉。

## 登记表

新增文件时在下面补一行，写清提示词要点、跑的模型和产出会话 id —— 文件名里只有模型名，其余只能靠这张表。

| 文件 | 提示词（要点） | 模型 | 时间 | 产出会话 |
|---|---|---|---|---|
| `pelican-bike/deepseek-v4.1-flash-1017.html` | 鹈鹕骑自行车（单文件 HTML 演示） | DeepSeek V4.1 flash 1017 | 2026-10 | — |
| `pelican-bike/minimax-m3.1-flash-free.html` | 鹈鹕骑自行车（单文件 HTML 演示，带播放/速度控制） | MiniMax M3.1 Flash Free | 2026-10 | — |
| `html-svg-2d-javascript/deepseek-v4.1-flash.html` | 章鱼骑自行车（单文件 HTML SVG 2D 动画，带播放/速度控制；后续在同一会话里修了触手路径、围巾遮挡、曲柄转向） | DeepSeek V4.1 Flash（`opencode-go`） | 2026-10-15 | `ses_ec06d2736ffe5Semt6V4cHioyb` |
| `pelican-bike-basic-prompt/iceman-contributor-free.html` | 鹈鹕骑自行车，一句话提示词；首版是静态 SVG，用户要求后才追加 CSS 动画 | Iceman Contributor Free（`opencode-go`） | 2026-10-28 | `ses_e7d52818bffeZZeOZOBqe6ZWDU` |
| `pelican-bike-basic-prompt/hunyuan-4.html` | `Generate an HTML file that renders an SVG of a pelican riding a bicycle`（一句话提示词原文；单文件 HTML，内嵌 SVG 并自带循环动画） | 混元 4（Hunyuan 4） | 2026-11-05 | — |
| `pelican-bike-basic-prompt/mimo-v2.6-pro.html` | `Generate an HTML file that renders an SVG of a pelican riding a bicycle`（一句话提示词原文；单文件 HTML，内嵌 SVG；首版静态，用户指出后同会话补单时钟 rAF 循环动画） | MiMo V2.6 Pro | 2026-11-05 | — |
| `pelican-bike-basic-prompt/hungerg-free.html` | `我在使用这个模型，请用鹈鹕骑自行车测试一下它的能力`（附模型选择器截图；单文件 HTML，内嵌 SVG；rAF 同时钟驱动车轮、曲柄、双腿与视差，带暂停和调速） | HungerG Free | 2026-11-27 | `session-044f6e70-7018-4d76-ade0-2ac4c579da92` |
| `pelican-bike-svg-animation/hunyuan-4.1-flash.html` | `用 HTML 画一个“鹈鹕骑自行车”的动画`（中文详细要求，原文见下；单文件 HTML，SVG 绘制，纯 CSS + SMIL 循环动画，无 JS） | 混元 4.1 Flash（Hunyuan 4.1 Flash） | 2026-12-19 | — |
| `pelican-bike-svg-animation/subq-savant-1.5.html` | 同上（单文件 HTML，SVG + CSS + rAF 两段式 IK，带 `prefers-reduced-motion`） | SUBQ SAVANT 1.5 | 2026-12-24 | `session-55462979-9a26-49f3-a0ce-73a2fc7d58e7` |

早期条目的提示词原文未存档（上表写的是任务要点）；`pelican-bike-basic-prompt/` 这一组存了下面两句原文：

```
Generate an HTML file that renders an SVG of a pelican riding a bicycle
我在使用这个模型，请用鹈鹕骑自行车测试一下它的能力
```

（Iceman 那次同一会话里追加的两句：「你那个文件并没有看到呀」——只贴代码未落盘；「这应该是一个动画呀」——补动画。混元 4 那次没有追加要求，动画是首版自带的。MiMo V2.6 Pro 首版是静态 SVG，用户指出「当然应该把动画加上的呀」后在同一份文件上补循环动画。HungerG Free 用的是中文能力测试提示词，并附模型选择器截图。）

`pelican-bike/`、`pelican-bike-basic-prompt/` 与 `pelican-bike-svg-animation/` 是三套不同提示词的产物，别混着比：`pelican-bike/` 产出的两版都自带控制面板与丰富场景；`pelican-bike-basic-prompt/` 是"一句话要求"，其中 Iceman、混元 4、MiMo V2.6 Pro 三份答卷用的是同一句英文提示词，可直接对比；`pelican-bike-svg-animation/` 是中文详细要求。HungerG Free 同题但不同提示词，不属于这三份的同提示词对照组；原计划另建 `pelican-bike-zh-test/`，当前文件沙箱拒绝创建新目录，因此暂存于原目录并在此标记。

`pelican-bike-svg-animation/` 的提示词原文：

```text
用 HTML 画一个“鹈鹕骑自行车”的动画。

要求：
- 输出一个完整的 HTML 文件，页面中用 SVG 绘制鹈鹕和自行车。
- 动画要能体现出“骑行”这个动作，例如车轮转动、鹈鹕蹬踏等；可以使用 CSS 动画、SMIL 等与 SVG 相关的技术。
- 代码保持简洁可读，关键部分加上简短注释，方便我直接打开文件查看效果。
```

同一次章鱼任务里其他模型的产出（`octopus-bike.html` 等）没有入库。

产物之间的横向对比结论不放在这里，见：

- [`../knowledge/eval-and-model/eval-comparison/鹈鹕骑自行车-两版实现与性能对比.md`](../knowledge/eval-and-model/eval-comparison/鹈鹕骑自行车-两版实现与性能对比.md)
- [`../knowledge/eval-and-model/eval-comparison/鹈鹕骑自行车-Iceman版动画失效与验证方法.md`](../knowledge/eval-and-model/eval-comparison/鹈鹕骑自行车-Iceman版动画失效与验证方法.md)
- [`../knowledge/eval-and-model/eval-comparison/鹈鹕骑自行车-混元4版实测与四版对比.md`](../knowledge/eval-and-model/eval-comparison/鹈鹕骑自行车-混元4版实测与四版对比.md)
- [`../knowledge/eval-and-model/eval-comparison/鹈鹕骑自行车-MiMo版实测与五版对比.md`](../knowledge/eval-and-model/eval-comparison/鹈鹕骑自行车-MiMo版实测与五版对比.md)
- [`../knowledge/eval-and-model/eval-comparison/鹈鹕骑自行车-混元4.1Flash与SUBQ-SAVANT1.5对比.md`](../knowledge/eval-and-model/eval-comparison/鹈鹕骑自行车-混元4.1Flash与SUBQ-SAVANT1.5对比.md)

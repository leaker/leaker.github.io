---
title: "给 Mac 输入法加上边打字边翻译：灵译输入法 RimeLingo"
date: 2026-11-23T00:00:00+08:00
cover: /images/2026/11/rime-lingo-cover.webp
description: 给 Mac 的中文输入法加上边打字边翻译：照常打中文，译文出现在光标旁边，按一下快捷键就上屏。翻译首选在本机跑的 Hy-MT3。
categories:
  - works
tags:
  - rimelingo
  - rime
  - macos
  - swift
  - input-method
  - translation
  - hy-mt3
---

> 2026-12-22 更新：翻译现在首选在本机跑的 Hy-MT3，macOS 内置翻译保留作备选。补了「换成 Hy-MT3」一节，截图也换成了新版的。

# 起因

我写东西习惯先用中文把意思打出来，要发英文或日文的时候再翻译一遍。流程是打完、复制、切到翻译工具、贴回来，要么就是从输入法的 AI 菜单里点翻译。每次都不长，但每次都断一下。

Gboard 有个翻译输入，打字的时候译文就跟在旁边，满意了直接上屏，我一直想在 Mac 上有一个。用 macOS 的快捷指令凑过一次，键盘触发的时候弹出来的是一个输入对话框，拿不到选中的文字。从菜单里点倒是能用，但那就和原来一样了。

所以干脆改输入法本身。灵译输入法（RimeLingo）基于开源的 [AIME](https://github.com/zoolapp/aime)，引擎是 [RIME](https://rime.im)，平时的拼音输入沿用它们的，我加的是翻译这一块。仓库在 [leaker/rime-lingo](https://github.com/leaker/rime-lingo)。

# 用起来是这样

在任意输入框按 {{< kbd "⌃⌥⌘E" >}}（译成英文）或 {{< kbd "⌃⌥⌘J" >}}（译成日文），然后照常打中文。译文出现在光标旁边，中文改了它跟着变。{{< kbd "⌥↩" >}} 上屏译文，{{< kbd "↩" >}} 上屏中文。

![边打中文边出英文翻译](/images/2026/12/rimelingo-live-translation.webp)

已经写好的文字也行：选中一段，按同样的快捷键，{{< kbd "⌥↩" >}} 替换选区。网页正文和 PDF 这种只读内容里的选区读不到，这个没办法。

![选中文字翻译](/images/2026/12/rimelingo-selection.webp)

除了英文日文，别的语言可以在设置里加，每种配一个快捷键。

# 换成 Hy-MT3

刚发布的时候，翻译走的是 macOS 内置翻译，也就是 Apple 的端侧模型，不用下载，开着 Apple 智能就能用。用下来发现它经常把意思翻错，句子本身又是通顺的，不对着原文看不出来：

| 我打的 | Apple 端侧模型 | Hy-MT3 30B |
| --- | --- | --- |
| 今天发烧，想请一天年假。 | I have a fever today and want to take a year's leave. | I have a fever today and would like to take a day of annual leave. |
| 这段代码我晚点帮你看。 | I'll show you this code later. | I'll take a look at this code for you later. |
| 你借我的那本技术书我看完了，明天带公司还给你。 | You finished reading the technical book I lent you. Bring it back to the company tomorrow. | I've finished reading the technical book you lent me—I'll bring it back to you at the office tomorrow. |

请一天假变成了请一年，书是谁借给谁的也反了。

中间绕过一次路：先拿词表把口语改写成标准说法，再交给系统翻译。用 70 句调试时没见过的句子测中译日，完全正确的也就六成左右。这套改写后来撤掉了，首选换成腾讯开源的翻译模型 Hy-MT3。

中译日拿 120 句日常消息测，让 GPT 盲评，结果是这样：

| 模型 | 完全正确 | 下载大小 | 建议内存 |
| --- | --- | --- | --- |
| Apple 端侧模型 | 39% | 不用下载 | |
| Hy-MT3 1.8B | 48% | 1.91 GB | 8 GB 以上 |
| Hy-MT3 7B | 74% | 4.36 GB | 16 GB 以上 |
| Hy-MT3 30B | 82% | 17.8 GB | 36 GB 以上 |

Apple 那行和下面三行不是同一轮评的，同一份译文两轮之间会差几个点，看个大概就行。

30B 反而比 7B 快，在 M4 Pro 上短句是 0.52 秒对 0.80 秒。它是 MoE，每次只用到一小部分参数，不过内存要占 17 GB。

模型在设置的「翻译」页下载，会按这台 Mac 的内存推荐一个，下完自动选用。它在本机跑，不需要 Apple 智能，文字不出这台 Mac。

![设置里的翻译模型](/images/2026/12/rimelingo-translation-models.webp)

这么大一块内存总不能一直占着，所以平时它就是个普通的中文输入法，按下翻译快捷键才载入模型，要等几秒到二十秒左右，关掉翻译马上释放。

![正在载入翻译模型](/images/2026/12/rimelingo-loading.webp)

天天要翻译的话，把「开启翻译功能时才启动翻译服务」关掉，开机登录后模型就载入好，不用每次等。

macOS 内置翻译没有去掉，留着作备选：没下载 Hy-MT3 时用的就是它，下载了也随时能在设置里换回来，要 macOS 26 以上并开着 Apple 智能。也可以填一个兼容 OpenAI API 的在线服务，这时文字才会发到你填的地址，并且要在设置里单独允许一次。这两种可以在翻译的同时顺手润色，Hy-MT3 不行，它只按原文翻。

# 安装

系统要 macOS 15 以上、Apple 芯片。下载磁盘映像，双击里面的图标，点「安装」。

![安装窗口](/images/2026/11/rimelingo-dmg.webp)

首次安装后我自己先踩了一个：输入法能选中，中文英文都打不出来。系统日志里是这个：

```text
imklaunchagent: LaunchInputMethod() Error, status=-50
```

负责拉起输入法的系统进程从登录起就一直在跑，不认识刚装的输入法。注销再登录，或者执行下面这行就好：

```bash
killall imklaunchagent TextInputMenuAgent TextInputSwitcher
```

# 最后

MIT 许可，代码在 [github.com/leaker/rime-lingo](https://github.com/leaker/rime-lingo)，网站是 [rimelingo.top](https://rimelingo.top/)。设置界面目前只有中文。

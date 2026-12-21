+++
title = "misaka10987 的排版指南"
published = 2026-12-22
description = ""
image = ""
tags = []
category = ""
draft = true
lang = ""
+++

# misaka10987 的排版指南

这篇主要是我基于经验，在编写 markdown 文件时的一些审美偏好。

## 空格

### 「盘古之白」

[盘古之白](https://github.com/vinta/pangu.js/) 是在混排时中西文之间的空白的戏称。虽然 web 标准已经增加了 `text-autospace` 属性用于自动插入空格，并且 [有相当的理由](https://stblog.penclub.club/posts/StopPanguing/) 支持我们不这样做，但这里的决定是：***保留盘古之白。*** 

- 有很多历史文档仍在使用盘古之白，两种标准并存让维护变得更加复杂；

- 事实上，并非所有中西文之间的空白都是纯粹排版审美上的；

- 人的输入习惯。

在中西文边界处，插入一个西文空格 ( ` ` , `U+0020` ).

```markdown
我是全宇宙的 Energy 的总量！（郭沫若）
```

### 特殊样式

**粗体** ，*斜体* ，***粗斜体*** ，[链接](https://example.com/) ，`等宽` ，$\LaTeX$ 文本周围需要西文空格环绕。两个特殊样式之间不用加两个空格，西文段落中本来就有空格时也不需要额外加<del>（龙语十级）</del>。

```markdown
一个 **范畴** $\mathscr C$ 是指……
```

```markdown
Java programmers wear glasses because they can not `C#` .
```

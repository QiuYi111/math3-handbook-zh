---
title: 用文字搜索
---

按名称或模式搜索时需要陈述的符号。有时你只知道书中的定理名称，例如“柯西中值定理”，却不知道 Mathlib 如何表述它。这时可以按关键词搜索。

## 用 LeanSearch 搜索

LeanSearch 是北京大学开发的一个搜索引擎，用来在 Mathlib 中按自然语言查找 [@gao2024leansearch]。作者用语言模型把 Mathlib 的每条形式化陈述翻译成英文的非正式陈述，并把这样的配对存入数据库。查询先由语言模型扩写、改得更精确，再与这些非正式陈述按含义相似度（而非字面相似度）比对。所以，查询“柯西中值定理”会找到引理 `exists_ratio_deriv_eq_ratio_slope`，尽管该引理的名称中一个查询词都没有。在该引理处（见固定版本），其陈述如下：

```text
exists_ratio_deriv_eq_ratio_slope (f : ℝ → ℝ) {a b : ℝ} (hab : a < b) (hfc : ContinuousOn f (Set.Icc a b))
  (hfd : DifferentiableOn ℝ f (Set.Ioo a b)) (g : ℝ → ℝ) (hgc : ContinuousOn g (Set.Icc a b))
  (hgd : DifferentiableOn ℝ g (Set.Ioo a b)) : ∃ c ∈ Set.Ioo a b, (g b - g a) * deriv f c = (f b - f a) * deriv g c
```

用文字表述：若$f$和$g$在$[a, b]$上连续，在$(a, b)$上可导，则存在$c$属于$(a, b)$，使得$(g(b) - g(a))\, f'(c) = (f(b) - f(a))\, g'(c)$。这是书本中的定理，以不含除法的形式呈现，因此无需假设$g'(c) \ne 0$。

第6.3节的库`LeanSearchClient`从文件中以文字形式发送一个查询：

```text
#leansearch "Cauchy mean value theorem."
```

答案以名为 `#check` 的线条形式返回，按得分顺序列出名称。通过词语搜索可得到一组可能正确的候选答案，但并非证明。需用 `#check` 检查每个答案并阅读其陈述。模型可能将一个陈述在词语上接近查询但假设不同的引理排在较高位置。

## 服务来来去去

一个网络服务依赖于有人付费并持续维护的服务器。撰写本文时，LeanSearch 的网页已开放，但每次搜索均出现`Internal Server Error`，且命令`#leansearch`失败并显示`Could not parse response from LeanSearch server`。此前的文本搜索引擎 Moogle 已关闭。`LeanSearchClient`于2025年10月停止了对该服务的支持。另一个服务 LeanStateSearch 则直接实现目标：采用战术`#search`，无需文本，将当前目标发送至该服务。

请学习第6.1至6.3节的方法，这些方法可在你的电脑上独立使用，将服务作为辅助工具。接下来的文档和源代码始终可供参考。

## 说明书

数学库的文档是一个从源代码生成的网站，每个模块对应一个页面 [@mathlib2026]。页面按文件顺序列出每个声明及其语句和文档字符串。页面提供一个搜索框，可搜索名称，搜索内容来自名称的任意部分。

每个模块都以一段文档字符串描述该文件。对数模块的开头如下：

```text
# Real logarithm

In this file we define `Real.log` to be the logarithm of a real number. As usual, we extend it from
its domain `(0, +∞)` to a globally defined function. We choose to do it so that `log 0 = 0` and
`log (-x) = log x`.
```

本节的约定，用作者的话来说是：`Real.log`在每个实数处都有定义。许多模块的文档字符串设有“主要定义”和“主要陈述”标题，列出文件中的重要名称。请先阅读这些内容。

## 源代码

数学库的源代码位于你的项目中的`.lake/packages/mathlib`。在`grep`中搜索，可以找到每个命题和每条证明中出现的词语，以及对应的文件和行号。该搜索会列出名称包含`log`的定理，然后是`sub_one`：

```text
$ cd .lake/packages/mathlib
$ grep -rnE "^theorem [a-z_]*log[a-z_]*sub_one" Mathlib | cut -d" " -f1-2
Mathlib/Analysis/SpecialFunctions/Log/Basic.lean:259:theorem log_lt_sub_one_of_pos
Mathlib/Analysis/SpecialFunctions/Log/Basic.lean:306:theorem log_le_sub_one_of_pos
Mathlib/RingTheory/PowerSeries/Log.lean:147:theorem subst_log_exp_sub_one
```

源码展示了文档中没有的内容：每个引理的证明、作者的注释以及与其相邻的引理。需要注意的是，源码中写的是 `log x`，而不是 `Real.log x`，因为该文件位于 `Real` 命名空间中。在源码中搜索完整名称会找不到它。

## 询问人们

搜索都无效时，就提问。Lean 社区有一个聊天服务器 Zulip，其中有一个频道，专门回答“有没有 X 的代码？”这类问题。提供一个能编译的短文件，包含该陈述和`sorry`，读者就能把它粘贴到编辑器里。答案通常是一个名称，或者说明 Mathlib 用另一种形式陈述了这个事实。

::: check chk:srch-words
1. 为什么按词语搜索能找到一个引理，而它的名字里没有查询中的任何一个词？
2. 数学库的源码写的是`log_le_sub_one_of_pos`，而文档写的是`Real.log_le_sub_one_of_pos`。为什么？
3. 说出两处在网络服务无响应时能提供帮助的地方。
:::

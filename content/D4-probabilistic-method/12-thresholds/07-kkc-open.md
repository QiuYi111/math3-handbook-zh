---
title: 遗留问题
---

Park-Pham 定理解决了 Kahn 和 Kalai 的猜想，但留下了一些未解的问题。本节列出其中一些问题，以及本章没有证明的结果。

## 常数的取值

@thm:kkc-park-pham在$K = 46.2$时给出该猜想，证明没有尝试让这个常数变小。$2 \times 2$网格给出了下界。根据@sec:kkc-expectation的表，那里$\ell = 2$且$p_c/q > 1.297$，而猜想要求$p_c/q \le K \ln 2$。因此$K > 1.87$。

当$\ell$很大时，@prop:kkc-log-gap表明对数不能去掉。对于$n \times n$网格的各行，它给出
$$ \frac{p_c(\mathcal{F}_n)}{q(\mathcal{F}_n) \ln \ell(\mathcal{F}_n)} > \frac{n L}{(n + L) \ln n} , \qquad L = \ln \frac{n}{\ln 2} , $$
且当$n \to \infty$时，右边趋于$1$。因此不存在形如$p_c \le K q \, g(\ell)$的界，其中函数$g$满足$g(\ell)/\ln \ell \to 0$。对所有$\ell$或对大的$\ell$，$K$的最佳值在本章的文献中尚未确定。

## Talagrand 的问题

Talagrand 通过*选择过程*研究了随机子集$X_p$[@talagrand2006]。选择过程对类中的每个权函数取$X_p$中各点的总权重，并求这些总权重的最大值。他用覆盖的语言提出了一些猜想[@talagrand2010]。每个猜想都说：如果一个族在某种弱意义下是小的，那么某个覆盖能以显式方式体现这一点。@sec:kkc-conjecture的分数期望阈值源于这项工作。

Park 和 Pham 用与@sec:kkc-park-pham的片段法相近的方法[@parkpham2024b]，证明了一个关于选择过程的猜想。Talagrand 的另一个猜想说，存在常数$K'$，使得对每个非平凡上集$\mathcal{F}$，都有$q_f(\mathcal{F}) \le K' q(\mathcal{F})$。OpenAI 的一篇预印本（日期为2026年9月23日）声称给出了证明，并附有 Lean 中的形式化证明[@openai2026]。撰写时尚未经过同行评审，本章未使用它。如果该猜想成立，定理的两种形式在相差常数的意义下相同。

## 尖锐阈值

本章的阈值将$p_c$确定到常数倍或因子$\ln \ell$以内。它们没有说明$\mu_p(\mathcal{F})$从$\varepsilon$上升到$1 - \varepsilon$的窗口有多宽。当这个窗口比$p_c$小得多时，阈值是*尖锐的*。$G(n, p)$中的哈密顿圈有尖锐阈值，而包含三角形的性质没有。

Friedgut 给出了这方面的判据[@friedgut1999]。粗略地说，单调图性质除非接近局部性质（例如包含几个固定小子图之一），否则有尖锐阈值。他的定理使用了影响量和立方体$\{0, 1\}^X$上的傅里叶分析。它不能由本章的方法推出。

## 本章未涉及的内容

本章未加证明地陈述了@prop:kkc-jkv、@prop:kkc-montgomery和@thm:kkc-alwz，只提到后来的太阳花界和选择过程定理。

D7卷《极值组合学》继续研究太阳花和带禁止模式的集合系统。D18卷《随机图》详细讨论$G(n, p)$的阈值，包括哈密顿圈的尖锐阈值和相变。

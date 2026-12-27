---
title: 补充阅读
---

## 背景

Xavier Fernique 于1975年证明，熵积分对平稳高斯过程给出了正确的量级 [@fernique1975]。在同一工作中，他用含测度的积分对一般过程给出了界，即@prop:gnc-measure的右侧。他提出了一个问题：每个有界高斯过程是否都有这样的测度？Michel Talagrand 于1987年给出了证明 [@talagrand1987]。1996年，他在一篇论文的标题中使用了“generic chaining”这一名称 [@talagrand1996b]。2001年，他用划分序列替代了测度 [@talagrand2001]。

关于随机符号的问题悬而未决约25年。Witold Bednorz 和 Rafał Latała 于2014年解决了它 [@bednorzlatala2014]。Jinyoung Park 和 Huy Tuan Pham 在2024年的一篇论文中证明了@thm:gnc-selector[@parkpham2024b]，该定理也是 Talagrand 的一个猜想。

矩阵偏差不等式来自 Christopher Liaw、Abbas Mehrabian、Yaniv Plan 和 Roman Vershynin 的一篇论文 [@liaw2017]。本卷之外的一个应用是图的覆盖时间：随机游走访问全部顶点的平均时间。Jian Ding、James Lee 和 Yuval Peres 证明，顶点上的高斯过程可在常数因子内确定该时间，他们的证明用了$\gamma_2$[@dingleeperes2012]。

## 后续去处

N46 和 G42 研究高维凸体，其随机截面与投影是集合上的随机矩阵。P15 将矩阵偏差不等式用于非高斯的设计。

## 其他书籍

Talagrand 的书是该领域的标准参考书，其第2章和第3章包含第12.2节至第12.5节以及第12.6节的大部分内容 [@talagrand2021]。Vershynin 的书陈述了主要化测度定理，并展示了它的许多应用 [@vershynin2018，第8.5节至第9.2节]。

## Lean 形式化

Mathlib 已有高斯测度和覆盖数，但没有$\gamma_2$，也没有 Slepian 不等式和主要化测度定理 [@mathlib2026]。而@def:gnc-gamma只需要一个距离，因此计划将其作为一个新条目，与@exr:gnc-lean-sums中的计数事实一起加入。

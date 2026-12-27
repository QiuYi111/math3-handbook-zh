---
title: 练习
---

::: exercise exr:wpg-frieze-letters {level=1}
求每条饰带群的饰带群。

1. $\ldots$ L L L L $\ldots$
2. $\ldots$ b d b d $\ldots$
3. $\ldots$ H H H H $\ldots$
4. $\ldots$ p b p b $\ldots$，字母 p 和 b 在同一高度。
:::

::: exercise exr:wpg-lattice-type {level=1}
求以每组向量为基的格的类型：(1) $(3, 0)$，$(0, 2)$；(2) $(2, 0)$，$(1, \sqrt{3})$；(3) $(1, 2)$，$(2, -1)$；(4) $(2, 1)$，$(3, 3)$。
:::

::: exercise exr:wpg-hex-orders {level=1}
对于$\{2, 3, 4, 5, 6\}$中的哪个$n$，以$O$为中心、阶为$n$的旋转能将$\Lambda_6$映射到自身？
:::

::: exercise exr:wpg-reduce-hand {level=2}
用@alg:wpg-lattice-reduce化简基$(6, 1)$、$(10, 3)$。求该格的类型和面积。
:::

::: exercise exr:wpg-p4g-point-group {level=2}
列出 p4g 点群的八个矩阵。其中哪些矩阵，在 p4g 中有对应元素是反射？
:::

::: exercise exr:wpg-frieze-generators {level=2}
证明每个饰带群至多由三个元素生成。哪些饰带群只由一个元素生成？
:::

::: exercise exr:wpg-symmorphic-four {level=2}
证明@thm:wpg-seventeen中的群 pg、pmg、pgg 和 p4g 不是对称形态群，而其余十三个是对称形态群。
:::

::: exercise exr:wpg-brick-wall {level=2}
一面墙由尺寸为$2 \times 1$的砖砌成。第$k \le y \le k + 1$行的砖的角点为$(2m + k, k)$，其中$m$为整数。求这面墙的格、镜面和群。
:::

::: exercise exr:wpg-no-translations {level=3}
设$G$是一个等距变换的离散群，其唯一的平移是恒等变换。证明$G$是有限的，因此它是@thm:ipl-leonardo中的某一个群。
:::

::: exercise exr:wpg-crystallographic-cyclotomic {level=3}
给出@thm:wpg-crystallographic的第三种证明。证明当$R_{2\pi/n}$保持一个格时，$R_{2\pi/n}$的特征多项式有整数系数，并利用$e^{2\pi i/n}$在$\mathbb{Q}$上的次数。
:::

::: exercise exr:wpg-forced-lattice {level=3}
设$G$是一个离散的等距变换群，且满足$\Lambda \ne \{0\}$；再设$G_0$包含一个阶为$n \ge 3$的旋转。证明$G$是墙纸群。
:::

::: exercise exr:wpg-pm-pg {level=3}
证明：pm 和 pg 不是同构的抽象群，尽管它们具有相同的点群和相同的晶格。
:::

::: exercise exr:wpg-domain-p4g {level=3}
找出 p4g 的一个三角形基本域，并用@prop:wpg-domain-area检验它的面积。
:::

::: exercise exr:wpg-compute-name {level=3 compute=true}
用软件包`examples/G2/wallpaper`构造格基为$(3, 1)$、$(5, 2)$、生成元为$R_{\pi/2}$和$(S_0, (1/2, 1/2))$的群，以及基为$(1, 0)$、$(21/2, \sqrt{3}/2)$、生成元为$R_{2\pi/3}$和$S_0$的群。打印约化基、格的类型和每个群的名称。然后解释为什么`New`对基$(1, 0)$、$(0, 1)$和生成元$R_{\pi/2}$、$(S_0, (0, 1/2))$不适用。
:::

::: exercise exr:wpg-fedorov {level=4 source=fedorov1891}
费多罗夫给出了十七个平面群的首个完整列表 [@fedorov1891]。利用@schattschneider1978中的说明，将他的群与@thm:wpg-seventeen的各行对应起来。
:::

::: exercise exr:wpg-polya-motif {level=4 source=polya1924}
波利亚为十七个群中的每一个都画了一个图案 [@polya1924]。证明每个墙纸群$G$都是某个图案的完整对称群。取一个稳定子为平凡群的点$P$，在每个点$g(P)$处放上一个无对称性的小图案的像。
:::

::: exercise exr:wpg-full-symbols {level=4 source=schattschneider1978}
阅读@schattschneider1978中关于国际符号完整规则的内容。写出十七个群各自的完整符号，结合@fig:wpg-seventeen-a和@fig:wpg-seventeen-b中的图案，解释镜面和滑移轴对应的每一个字母。
:::

::: exercise exr:wpg-cost-list {level=4 source=conway2008}
找出所有形如@def:wpg-orbifold-signature的单词，使其在@thm:wpg-cost中的成本为$2$，并证明恰好有十七个@conway2008。
:::

## 谈谈它

- @thm:wpg-seventeen的证明是大量情形的细致研究，而@fig:wpg-flowchart的图表很简短。你该用哪一个来向朋友说明只有十七个群？
- 晶体学限制排除了阶为$5$的旋转。然而，某些平面镶嵌，例如彭罗斯镶嵌，关于某一点具有五重对称性。它们违背了本章中的哪一个假设？
- 项目：拍摄十种出现在墙壁、地板和布料上的图案，并用@fig:wpg-flowchart说出每种图案所属的群。哪些群比较常见？哪些群你没有找到？

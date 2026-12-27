---
title: 顺从群的作用与 Følner 序列
---

单个映射有先后两个时刻。两个可交换的映射给出一个时间网格，而更大的群则给出一个没有自然顺序的时间集合。我们还能对时间取平均吗？如果这个群有边界很小的有限集，就可以。在@fig:flr-opening中，只有正方形具有这一性质。哪些群有这样的集合？哪些定理对它们的作用成立？

::: figure fig:flr-opening {fig=n16-flr-opening width=0.95 panels=2}
走一步时离开的点。左：网格中边长为$8$的正方形向右移动$1$。在$64$个点中，有$8$个点离开。右：自由群中长度不超过$3$个字母的词，乘以字母$a$。在$53$个点中，有$27$个点离开。
:::

## 目标

学完本章后，你可以：

- 找出 Følner 序列，并证明顺从群的三个定义是一致的；
- 判断许多群是否为顺从群；
- 求不变测度，并证明顺从群作用的平均遍历定理；
- 对$\mathbb{Z}^d$的立方体证明逐点定理，并给出一个使该定理不成立的区间序列；
- 用 Ledrappier 的作用和群中的球进行计算。

## 预备知识

你需要第1、3和5章，尤其是均值遍历定理（@thm:bkh-von-neumann），以及第4章的@lem:wmx-pi-dense。从N6部分你需要巴拿赫-塔斯基悖论（@def:riem-paradoxical）、维塔利的覆盖引理（@thm:ldiff-vitali-lemma）和里斯测度定理（@thm:rmk-riesz）。从N7部分你需要巴拿赫极限（@thm:hahn-banach-limit-exists）和严格分离（@thm:hahn-separation-strict）。从P1部分你需要博雷尔-坎泰利引理（@thm:borel-cantelli-second），从P3部分你需要条件期望（@thm:cexp-l2-projection）。@sec:flr-beyond的结尾使用了第8章的熵。

群都是可数的。对$g \in \Gamma$和$F, K \subseteq \Gamma$，记$gF = \{ gx : x \in F \}$、$FK = \{ xy : x \in F, y \in K \}$和$F^{-1} = \{ x^{-1} : x \in F \}$。$F$中点的个数是$\lvert F \rvert$。像$[0, n)$这样的区间表示整数集合。

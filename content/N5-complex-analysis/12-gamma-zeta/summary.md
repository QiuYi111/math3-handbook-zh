---
title: 本章小结
---

- 函数元素是某个圆盘上的全纯函数。沿路径的延拓，是由覆盖该路径的圆盘上的一系列函数元素组成的链，其终点与所选链无关（@def:gz-function-element，@def:gz-continuation-path，@thm:gz-uniqueness）。
- 沿端点固定的同伦路径延拓，结果相同。在单连通区域上，若一个函数元素沿每条路径都能延拓，则它能延拓到整个区域（@thm:gz-monodromy）。沿绕$0$的路径延拓后，$\log z$和$\sqrt z$的值会改变。
- 一个级数的收敛圆可能是一个自然边界，例如$\sum z^{2^n}$（@def:gz-natural-boundary，@prop:gz-lacunary）所示。哈达玛间隙定理给出了更多这样的例子（@thm:gz-gap）。
- 欧拉积分在$\operatorname{Re} z > 0$上定义了$\Gamma$，且$\Gamma(z + 1) = z \Gamma(z)$把它延拓到$\mathbb{C}$中去掉整数$n \le 0$后的区域。在那里，它有简单极点，留数为$\frac{(-1)^n}{n!}$（@thm:gz-gamma-continuation，@prop:gz-gamma-residues）。
- 高斯极限与魏尔斯特拉斯乘积表明$\frac1\Gamma$是整函数，因此$\Gamma$无零点（@thm:gz-gamma-product，@cor:gz-gamma-no-zeros）。反射公式$\Gamma(z) \Gamma(1 - z) = \frac{\pi}{\sin \pi z}$和倍角公式随之成立（@thm:gz-reflection，@thm:gz-duplication）。贝塔函数为$\frac{\Gamma(a) \Gamma(b)}{\Gamma(a + b)}$（@def:gz-beta，@prop:gz-beta-gamma）。
- zeta函数$\sum n^{-s}$在$\operatorname{Re} s > 1$上全纯，且等于素数上的欧拉乘积，所以它在那里没有零点（@def:gz-zeta，@thm:gz-euler-product）。它可延拓到$\operatorname{Re} s > 0$，在$1$处有简单极点，留数为$1$（@thm:gz-zeta-continuation）。
- theta函数满足$\theta(\frac1t) = \sqrt t \, \theta(t)$（@def:gz-theta，@prop:gz-theta）。借助黎曼积分，它给出$\Lambda(s) = \pi^{-s/2} \Gamma(\frac s2) \zeta(s)$的函数方程$\Lambda(s) = \Lambda(1 - s)$，以及$\zeta$到$\mathbb{C} \setminus \{1\}$的延拓（@thm:gz-functional-equation）。
- $\zeta$有平凡零点$-2, -4, -6, \dots$，以及$\zeta(-n) = (-1)^n \frac{B_{n + 1}}{n + 1}$（@prop:gz-zeta-bernoulli）。其其他零点位于带状区域$0 \le \operatorname{Re} s \le 1$，关于直线$\operatorname{Re} s = \frac12$对称。
- $\zeta(1 + it) \ne 0$由不等式$3 + 4 \cos \phi + \cos 2\phi \ge 0$（@thm:gz-no-zeros-line）得出。这是素数定理$\pi(x) \sim \frac{x}{\ln x}$（@thm:gz-prime-number）的解析输入。黎曼猜想指出，该带状区域内的所有零点都位于直线$\operatorname{Re} s = \frac12$上。
- Lanczos的级数结合反射公式计算$\Gamma$，Borwein的权重计算$\zeta$。哈代函数的符号变化用于找出临界线上的零点$14.1347$、$21.0220$和$25.0109$（@alg:gz-lanczos，@alg:gz-zeta）。

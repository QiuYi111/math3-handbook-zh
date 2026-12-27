---
title: 本章小结
---

- 在特征$p > 0$下，所有绝对值都是非阿基米德的，有限域的代数扩张只有一个平凡绝对值（@prop:labs-characteristic-p）。位是等价非平凡绝对值的一个类（@def:labs-place）。
- 在非阿基米德域中，圆盘上每一点都是圆盘中心；两个圆盘要么嵌套，要么不相交；所有圆盘既开又闭（@prop:labs-discs）。$\mathbb{Z}_p$的圆盘是树的节点。
- 用$v(x) = -\log_c \lvert x \rvert$表示后，大小变成阶。单位圆盘是一个赋值环，它确定了这个位（@prop:labs-same-ring）。值群是离散的或稠密的（@prop:labs-value-group）。
- 有限多个不同的位相互独立：存在一个元素，它在每个位上都接近给定的元素（@thm:labs-weak-approximation）。对$\mathbb{Q}$，@alg:labs-approximate找到这样的元素。
- 在$k$上平凡的$k(t)$的位，是首一不可约多项式和$\infty$（@thm:labs-rational-places）。各阶按次数加权相加得$0$（@prop:labs-product-formula），@alg:labs-orders计算它们。
- 对每个半径$r > 0$，最大项的大小都是$K[x]$上的乘法范数（@thm:labs-gauss-norm）。这包含高斯引理。
- 阿基米德绝对值下的完备域是$\mathbb{R}$或$\mathbb{C}$（@thm:labs-archimedean）。因此，每个阿基米德绝对值都来自一个到$\mathbb{C}$的嵌入（@cor:labs-archimedean-embedding）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $k((t))$ | $k$上的洛朗级数域 | @sec:labs-definition |
| $D(a, r)$ | 闭圆盘 $\lvert x - a \rvert \leq r$ | @sec:labs-geometry |
| $D^{-}(a, r)$ | 开圆盘 $\lvert x - a \rvert < r$ | @sec:labs-geometry |
| $v(x)$ | 估值 $-\log_c \lvert x \rvert$ | @sec:labs-valuation |
| $v_K$ | $K$的赋值，值群为$\mathbb{Z}$ | @sec:labs-valuation |
| $\mathcal{O}_K$ | 赋值环 $\lvert x \rvert \leq 1$ | @sec:labs-valuation |
| $\mathfrak{m}_K$ | 最大理想 $\lvert x \rvert < 1$ | @sec:labs-valuation |
| $k$ | 值域$K$的剩余域$\mathcal{O}_K/\mathfrak{m}_K$ | @sec:labs-valuation |
| $\operatorname{ord}_P(f)$ | $P$在$f$中的指数 | @sec:labs-rational-functions |
| $\operatorname{ord}_\infty(f)$ | 分母的次数减去分子的次数 | @sec:labs-rational-functions |
| $\lVert g \rVert_r$ | 半径$r$的高斯范数 | @sec:labs-gauss-norm |
| $\lVert g \rVert$ | $r = 1$的高斯范数 | @sec:labs-gauss-norm |

---
title: 一种流通的产品
---

## 两个小维的代数

设$k$为一个域。代数$k[x]/(x^2)$以$1, x$为基，且满足一个规则$x^2 = 0$。将该规则替换为$x^2 = t$，其中$t \in k$为一个数。称此代数为$A_t$。它的基仍为$1, x$。对$k = \mathbb{C}$和$t \neq 0$，有$\mathbb{C}[x]/((x - \sqrt{t})(x + \sqrt{t}))$，这由中国剩余定理可知是$\mathbb{C} \times \mathbb{C}$。因此，当$t$离开$0$（@fig:lieh-opening）时，代数立即发生变化。

尝试用$M_2(k)$的$2 \times 2$矩阵进行同样的操作。一种新的乘积接近旧的乘积，其形式为
$$ a \ast b = ab + t\,m_1(a, b) + t^2m_2(a, b) + \cdots , $$ {#eq:lieh-opening}
具有双线性映射 $m_i$。映射 $m_1$具有 $64$个系数。但这种形式的每一项结合积都是旧的结合积，只是在其他坐标下表示。

模 $t^2$运算，因此仅 $m_1$重要。比较 $(a \ast b) \ast c$ 和 $a \ast (b \ast c)$ 中 $t$ 的系数。它们完全相等当且仅当
$$ a\,m_1(b, c) - m_1(ab, c) + m_1(a, bc) - m_1(a, b)\,c = 0 \qquad \text{for all } a, b, c . $$ {#eq:lieh-opening-cocycle}
坐标变换$a \mapsto a + t\varphi(a)$借助线性映射$\varphi$会使得$m_1$加上一个双线性映射
$$ (a, b) \mapsto a\,\varphi(b) - \varphi(ab) + \varphi(a)\,b . $$ {#eq:lieh-opening-coboundary}
模 $t^2$的乘积，在坐标变换下，是线性方程组 @eq:lieh-opening-cocycle模映射 @eq:lieh-opening-coboundary的解。这是一个上同调群。对于 $A = k[x]/(x^2)$，乘积 $x \ast x = t$具有 $m_1(x, x) = 1$。映射 @eq:lieh-opening-coboundary在 $(x, x)$处取值为 $2x\varphi(x) - \varphi(0)$，这是 $x$的倍数。因此 $m_1$不是这种形式。

公式@eq:lieh-opening-cocycle看起来像是群的上同调（第六章），李代数则有第三种形式。这三种结构都是在适当的环上的群$\operatorname{Ext}$。

::: check chk:lieh-opening
1. 推导@eq:lieh-opening-cocycle。
2. 对于哪个$t \in \mathbb{R}$，代数$A_t$在$\mathbb{R}$上是域？
3. 设 $A = k$。证明每一个双线性 $m_1$ 都具有形式 @eq:lieh-opening-coboundary。
:::

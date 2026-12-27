---
title: 例外的零测集
---

拉德马赫定理给出一个零测集，但对它不置一词。每个零测集都包含在这样的集合中吗？在直线上是的。在高维中，这取决于映射的坐标个数。

## 直线

每个点处都有拐角是不可能的：直线上的函数至多有可数多个拐角。诀窍是让斜率在每个点周围越来越小的尺度上，在$1$和$-1$之间振荡。@fig:lipf-null展示了康托尔集的前三个尺度。

::: proposition prop:lipf-null-line (直线上的每个零测集)
设$\mathcal{N} \subset \mathbb{R}$为任意测度为$0$的集合。存在函数$f \colon \mathbb{R} \to \mathbb{R}$，常数取$1$，它在$\mathcal{N}$的每一点都不可导。
:::

::: proof
*一串开集。* 存在包含$\mathcal{N}$的开集$G_1 \supseteq G_2 \supseteq \dots$，满足$|G_1| \le 2$，且对每个$k$有如下性质：若$I$是$G_k$的某个连通分支（一个开区间），则
$$ |G_{k+1} \cap I| \le \tfrac14 |I| . $$ {#eq:lipf-null-chain}
我们找到$G_1$，因为$\mathcal{N}$的外测度为$0$。给定$G_k$，对它可数多个连通分支$I$中的每一个，选取开集$G_I$，使得$\mathcal{N} \cap I \subseteq G_I \subseteq I$且$|G_I| \le \frac14 |I|$。令$G_{k+1}$为各集合$G_I$的并。则$|G_k| \le 2 \cdot 4^{1-k}$，所以$\bigcap_k G_k$是零测集。

*函数。* 对每个$k \ge 1$令$h = (-1)^k$在$G_k \setminus G_{k+1}$上成立，其余各处取$h = 0$。则$h$是博雷尔函数，且$|h| \le 1$。函数$f(x) = \int_0^x h(s) \, ds$恒等于$1$。

*斜率。* 设$x \in \mathcal{N}$。对每个$k$，令$I_k = (a_k, b_k)$为$G_k$中包含$x$的连通分支。在$I_k \setminus G_{k+1}$上$h = (-1)^k$，在$I_k \cap G_{k+1}$上$|h - (-1)^k| \le 2$。于是@eq:lipf-null-chain给出
$$ \Big| \frac{f(b_k) - f(a_k)}{b_k - a_k} - (-1)^k \Big| \le \frac{2 \, |I_k \cap G_{k+1}|}{|I_k|} \le \frac12 . $$ {#eq:lipf-null-slopes}
$f$在$I_k$上的斜率在$k$为偶数时至少为$\frac12$，在$k$为奇数时至多为$-\frac12$。这些长度满足$|I_k| \le |G_k| \le 2 \cdot 4^{1-k}$，因此趋于$0$。

*不可导。* 设$f$在$x$处可导。由于$a_k < x < b_k$，$I_k$上的斜率是$x$处两个商的平均值：
$$ \frac{f(b_k) - f(a_k)}{b_k - a_k} = \frac{b_k - x}{b_k - a_k} \cdot \frac{f(b_k) - f(x)}{b_k - x} + \frac{x - a_k}{b_k - a_k} \cdot \frac{f(x) - f(a_k)}{x - a_k} . $$
当$k \to \infty$时，这两个商都趋于$f'(x)$，所以$I_k$上的斜率趋于$f'(x)$。但由@eq:lipf-null-slopes可知它们并不收敛。
:::

::: figure fig:lipf-null {fig=n20-lipf-null width=0.95}
康托尔集的构造。(a) 围绕它的开集$G_1 \supset G_2 \supset G_3$。$G_1$是一个区间，$G_2$有$16$个区间，$G_3$有$256$个；在$G_k$的每个区间内，下一层集合的长度小于其四分之一。(b) 由前三个集合得到的函数$f$。它在$G_1 \setminus G_2$上以斜率$-1$下降，在$G_2 \setminus G_3$上以斜率$1$上升。方框显示了一步放大。
:::

对测度而言，这有一个推论。设$\mu$是直线上在紧集上有限的博雷尔测度，并假设每个利普希茨函数$f \colon \mathbb{R} \to \mathbb{R}$在$\mu$-几乎每一点处可导。则对每个博雷尔零测集$\mathcal{N}$都有$\mu(\mathcal{N}) = 0$，否则命题中的函数就是反例。所以$\mu$关于勒贝格测度有密度。

## 高维空间

本节其余部分只陈述结果而不证明，后面的证明也不会用到它们。

在维度$n \ge 2$中，图像的前半部分发生了变化。在$\mathbb{R}^n$中，存在一个测度为$0$的集合，它包含每个利普希茨函数$f \colon \mathbb{R}^n \to \mathbb{R}$的至少一个可微点。这是 Preiss 的结果@preiss1990。任何零测集，只要它是可数个开集的交集，并且包含每一条经过两个不同有理坐标点的直线，就都具有这一性质@preisspeight2015。因此，该命题对二元实值函数不成立。

Preiss 和 Speight 证明，对于每个$n > 1$，在$\mathbb{R}^n$中存在一个零测集，它包含每个利普希茨映射$f \colon \mathbb{R}^n \to \mathbb{R}^{n-1}$的至少一个可微点@preisspeight2015。因此，$n - 1$个坐标太少了。对于$n$个及更多坐标，他们引用了已宣布的结果，这些结果指向相反的方向：此时$\mathbb{R}^n$中的每个零测集都是某个利普希茨映射的坏集。

关于测度的陈述在每一维中都成立。De Philippis 和 Rindler 证明了以下结论 [@dephilippisrindler2016, 定理 1.14]：设 $\mu$是定义在 $\mathbb{R}^n$上的正Radon测度，且每一个Lipschitz函数 $f \colon \mathbb{R}^n \to \mathbb{R}$在 $\mu$-几乎每一点处可微，则 $\mu$关于勒贝格测度绝对连续。

例如，设$\mu$为$\mathbb{R}^2$中轴$\{x_2 = 0\}$上的长度。函数$|x_2|$具有常数$1$，且在轴上的任何点都不可微。在第 4 章中，我们使用一种仅沿集合的切线方向观察的导数。

::: check chk:lipf-null-sets
1. 为什么证明中在@eq:lipf-null-chain里使用$\frac14$？$\frac12$够用吗？
2. 如果$\mathcal{N}$为空且$G_1$为空，那么$f$在构造中是什么？
3. 设$\mathcal{N} = \mathbb{Q} \cap [0, 1]$。与@ex:lipf-sum中的函数比较：在每种情况下，差商在$\mathcal{N}$的一个点处有什么表现？
:::

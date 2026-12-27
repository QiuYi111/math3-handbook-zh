---
title: 练习
---

::: exercise exr:uqe-permutation {level=1}
设$T$是有限集$X$的一个排列。求$M(X, T)$及其遍历测度。在什么情况下$T$是唯一遍历的？
:::

::: exercise exr:uqe-three-ergodic {level=1}
写出二倍映射的三个遍历测度。其中哪几对是相互奇异的？
:::

::: exercise exr:uqe-fibonacci-word {level=1}
分别写出由@ex:uqe-fibonacci的每个$\zeta^n(a)$开头的无限词的前十个字母。其中$a$的占比是多少？
:::

::: exercise exr:uqe-torus-rotation {level=1}
$\mathbb{T}^2$ 由 $(\sqrt2, 2\sqrt2)$ 旋转是否是唯一遍历的？如果不是，请找出 $C(\mathbb{T}^2)$ 中一个非常数的不变函数。
:::

::: exercise exr:uqe-constant-limit {level=2}
设$T : X \to X$在紧致度量空间上连续。证明$T$是唯一遍历的，当且仅当对每个$f \in C(X)$，存在一个数$c(f)$，使得对每个$x \in X$都有$A_N f(x) \to c(f)$。收敛性不要求一致成立。
:::

::: exercise exr:uqe-no-limit {level=2}
找出一个属于$\Sigma_2$且对任何测度都不具典型性的点。描述两个由$\frac1N \sum_{n<N} \delta_{\sigma^n x}$的子列极限构成的测度。
:::

::: exercise exr:uqe-odometer-mixing {level=2}
证明以$2$为底的里程表极小且不是弱混合的。求特征值$e^{2\pi i / 8}$的一个特征函数。
:::

::: exercise exr:uqe-powers-of-three {level=2}
对于$n \le 1000$，数$3^{n^2}$的首位数字从$1$到$9$，出现次数为$309, 173, 132, 88, 71, 74, 64, 51, 38$。极限占比是多少？哪个计数与规律相差最远？
:::

::: exercise exr:uqe-thue-morse-matrix {level=2}
1. 求小金-莫尔斯代换的矩阵$Q$、它的特征值、佩龙向量以及字母频率。
2. 写出长度为$3$的六个词的行$\zeta_3(w)$，并用它们证明这六个词的频率都是$\frac16$。
:::

::: exercise exr:uqe-uncountable {level=3}
证明二倍映射在$M(\mathbb{T}, T)$中具有不可数多个遍历测度。
:::

::: exercise exr:uqe-circle-homeo {level=3}
设$f$是保持方向的圆周同胚，有无理旋转数$\rho$。由@thm:erg-circle-homeo知，它恰有一个不变测度$\mu$。

1. 证明对每个点$x$都有$\mu(\{x\}) = 0$。
2. 设$h(x) = \mu([0, x)) \bmod 1$。证明$h$连续，且$h \circ f = R_\rho \circ h$。
3. 证明$f$是极小的，当且仅当$h$是同胚。
:::

::: exercise exr:uqe-linear-term {level=3}
设$n^2\alpha$与$n \ge 0$对$1$模等分布。证明对每个实数$\beta$，$n^2 \alpha + n\beta$对$1$模等分布。对所有$\beta$使用同一个斜积，并证明对每个整数$l \ne 0$，$e^{2\pi i l (n^2 \alpha + n\beta)}$在$n < N$上的平均值对$\beta$一致地趋近于$0$。
:::

::: exercise exr:uqe-word-count {level=3}
设$P(l)$为该图灵-莫尔代换语言中长度为$l$的词的个数。

1. 证明对每个$l \ge 1$都成立$P(l) \le 8l$。
2. 证明 $P(2j) = P(j) + P(j + 1)$ 和 $P(2j + 1) = 2P(j + 1)$ 对于 $j \ge 2$ 成立。
3. 求 $P(l)$ 对 $l \le 8$ 的导数。
:::

::: exercise exr:uqe-skew-k {level=3}
设$\alpha$为无理数，$k \ne 0$为整数。证明勒贝格测度对$F(x, y) = (x + \alpha, y + kx)$在$\mathbb{T}^2$上是遍历的。$F$的所有不变测度是什么？
:::

::: exercise exr:uqe-minimal-torus {level=4 source=furstenberg1961}
证明@thm:uqe-minimal-torus。设$q_1 = 1000$且$q_{i+1} = 1000^{i+1} q_i$，并设$\alpha = \sum_{i \ge 1} \frac{1}{q_i}$。设$g_i : \mathbb{T} \to [0, 1]$是周期为$\frac{1}{q_i}$的函数：在$[0, \frac{100^{-i}}{q_i}]$到$0$的区间上，它是高度为$1$的帐篷函数；在$[0, \frac{1}{q_i}]$的其余部分，它等于零。

1. 证明$G = \sum_i g_i$几乎处处有限，且$\sum_i (g_i \circ R_\alpha - g_i)$一致收敛于连续函数$c$。
2. 证明$m$对于$F(x, y) = (x + \alpha, y + c(x))$不是遍历的。
3. 假设$F$不是极小的。找出一个整数$l \ge 1$和连续函数$h : \mathbb{T} \to \mathbb{T}$，使$h(x) = l \, G(x) \bmod 1$几乎处处成立。
4. 证明这是不可能的。
:::

::: exercise exr:uqe-minimal-subshift {level=4 source=oxtoby1952}
证明@thm:uqe-minimal-subshift。取$n_i = 2^{i+3}$为@eq:uqe-oxtoby中的一个元素，令$X$为所有双边序列的集合，这些序列中每个有限词都出现在某个$A_i$或$B_i$中。
:::

::: exercise exr:uqe-discrepancies {level=2 compute=true}
计算$n^2\sqrt2$、$n^2\pi$和$n^3\sqrt2$模$1$的星差，对$N = 10^2, 10^3, \dots, 10^6$进行运算。将$\log D_N^*$对$\log N$拟合成一条直线，并给出三个斜率。如何得到$n^3\sqrt2 \bmod 1$足够多的有效数字？
:::

::: exercise exr:uqe-lean {level=2 lean=true}
用 Lean 与 Mathlib 证明：两个不变概率测度的凸组合仍是不变概率测度。
:::

## 讨论一下

一个程序绘制了轨道上$10^6$个点的分层直方图。朋友说：“所以该映射是唯一遍历的。”这个直方图支持什么结论？接下来你会证明什么？

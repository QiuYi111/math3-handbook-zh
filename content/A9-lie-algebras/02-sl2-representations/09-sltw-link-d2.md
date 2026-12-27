---
title: 链接：单峰序列
---

如果由计数得到的数字序列是模中某一奇偶性权重的重数列表，那么这个序列一定先上升后下降。本节把这一想法应用于方框中的分拆。

## 方框中的分拆 {#sec:sltw-link-d2-box link=D2}

根据 D2（@thm:qan-partitions-in-box），高斯二项式系数$\binom{a + b}{a}_q$中$q^s$的系数是$p(s)$，即把$s$分成适合方框$a \times b$的分拆数：最多$a$个部分，每部分至多$b$。对于$3 \times 3$方框，
$$ \binom{6}{3}_q = 1 + q + 2q^2 + 3q^3 + 3q^4 + 3q^5 + 3q^6 + 2q^7 + q^8 + q^9 , $$ {#eq:sltw-box-three}
其中$20 = \binom{6}{3}$，当$q = 1$时（@fig:sltw-gaussian）。

::: figure fig:sltw-gaussian {fig=a9-sltw-gaussian width=0.95}
$20$个位于$3 \times 3$方框中的分拆，按大小排列成列。各列中的分拆数分别为$1, 1, 2, 3, 3, 3, 3, 2, 1, 1$。一个$s$的分拆在模$S^3V(3)$中的权为$9 - 2s$。
:::

对称性$p(s) = p(ab - s)$就是@prop:qan-symmetry。它来自方框中分拆的补集。那个$p$能上升到中间，则更难。这是西尔维斯特（Sylvester）定理，@thm:qan-unimodal，D2 中只陈述了它，没有证明。

## 对分拆的作用 {#sec:sltw-link-d2-action link=D2}

Stanley@stanley1980和 Proctor@proctor1982用$\mathfrak{sl}_2$的作用证明了该定理。主要步骤是构造一个模，它以方框中的分拆为基，并以大小作为权。

取模$S^aV(b)$，其作用为@eq:sltw-symmetric-action。设$v_0, \dots, v_b$为$V(b)$的标准基。根据@thm:wedge-symmetric-basis，乘积$v_{i_1}v_{i_2} \cdots v_{i_a}$（其中$b \ge i_1 \ge i_2 \ge \dots \ge i_a \ge 0$）构成$S^aV(b)$的一组基。这样的指标序列是一个分拆，至多$a$个部分，每部分至多$b$，其中指标$0$被略去。因此，把方框中分拆$\pi$对应的乘积记为$v_\pi$。由于$v_i$的权为$b - 2i$，
$$ hv_\pi = \sum_{j=1}^{a} (b - 2i_j)\, v_\pi = (ab - 2\lvert \pi \rvert)\, v_\pi . $$ {#eq:sltw-box-weight}

所以$h$在这个基上是对角的，权$ab - 2s$的重数为$p(s)$。现在@prop:sltw-symmetric完成证明。它说：对于$\lambda \ge 0$，$n_{\lambda + 2} \le n_\lambda$。取$\lambda = ab - 2s$，这就得到
$$ p(s - 1) \le p(s) \qquad \text{for } 1 \le s \le ab/2 , $$
并且$n_{-\lambda} = n_\lambda$是$p(ab - s) = p(s)$。所以$p$上升至中间然后下降。这证明了@thm:qan-unimodal，借助$n = a + b$和$k = a$。

根据@eq:sltw-symmetric-action和@eq:sltw-action，算子$f$作用在一个分拆上，就是在所有可能的位置添加一个格：
$$ fv_\pi = \sum_{\pi'} (\text{a positive integer}) \cdot v_{\pi'} , $$
作用在方框中那些由$\pi$再加一个格得到的分拆$\pi'$上。例如，在$3 \times 3$方框中，$f$把$v_2v_0v_0$送到$3v_3v_0v_0 + 2v_2v_1v_0$，把$v_1v_1v_0$送到$4v_2v_1v_0 + v_1v_1v_1$。@exr:sltw-partitions-in-a-box计算了系数，并得出了一个更强的结论。

::: example ex:sltw-cubic-power (3×3 方框的模)
对于$a = b = 3$，权重$9, 7, 5, 3, 1$的重数依次为$1, 1, 2, 3, 3$。由@eq:sltw-multiplicity、$a_9 = 1$、$a_7 = 0$、$a_5 = 1$、$a_3 = 1$和$a_1 = 0$可得，所以
$$ S^3V(3) \cong V(9) \oplus V(5) \oplus V(3), \qquad 20 = 10 + 6 + 4 . $$
就@eq:sltw-box-three而言，这三个项分别是三个字符串$1 + q + \dots + q^9$、$q^2 + \dots + q^7$和$q^3 + \dots + q^6$。
:::

## 比单峰更广泛 {#sec:sltw-link-d2-sperner link=D2}

沿对角线反射一个图，会把盒子$a \times b$变成盒子$b \times a$。因此$S^aV(b)$和$S^bV(a)$具有相同的重数，由@prop:sltw-complete-reducibility可知它们是同构的。这种同构称为赫尔米特互反。对于$a = 2$和$b = 3$，它给出$S^2V(3) \cong S^3V(2) \cong V(6) \oplus V(2)$，其维数为$10$。

斯坦利利用这个作用得到了一个更强的结论。按图示的包含关系，把盒子中的划分排列起来。一组划分中，如果没有任何一个包含另一个，这样的集合称为反链。所有大小相同$s$的划分构成一个反链，共有$p(s)$个元素。

斯坦利定理指出，盒子$a \times b$中的任何反链所含元素都不超过$p(\lfloor ab/2 \rfloor)$个[@stanley1980]。

@exr:sltw-partitions-in-a-box用算子$f$来证明它。

::: check chk:sltw-link-d2
1. 按大小列出$2 \times 2$框中的划分，并分解$S^2V(2)$。
2. 哪个权重对应$S^aV(b)$中的空划分，其原始向量是什么？
3. $S^2V(b)$对于$b = 4$有哪些项？
:::

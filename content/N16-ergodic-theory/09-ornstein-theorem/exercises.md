---
title: 练习
---

::: exercise exr:orn-two-three {level=1}
说出一个能区分$(\frac12, \frac12)$和$(\frac13, \frac13, \frac13)$的平移的不变量。再说出一个不能区分它们的不变量。
:::

::: exercise exr:orn-six {level=1}
找出一个具有六个符号、熵为$2$比特的法则。
:::

::: exercise exr:orn-spectral {level=1}
证明同构系统是谱同构的（@def:kpm-spectral-isomorphism）。
:::

::: exercise exr:orn-six-brackets {level=1}
将梅沙尔金编码应用于文本$(1 \; (0 \; )1 \; (0 \; )0 \; )1$，然后返回。
:::

::: exercise exr:orn-product {level=2}
证明$p$与$q$的平移的乘积同构于$p \times q$的平移。哪一个法则属于两个独立的公平硬币？
:::

::: exercise exr:orn-square {level=2}
证明系统$(A^{\mathbb{Z}}, p^{\mathbb{Z}}, \sigma^n)$对于每个$n \ge 1$都与一个伯努利移位同构。它的熵是多少？
:::

::: exercise exr:orn-triangle {level=2}
证明$\bar d(\mu, \rho) \le \bar d(\mu, \nu) + \bar d(\nu, \rho)$。提示：用条件法则，把两个最优连接在中间过程上拼起来，再对所有平移取平均。
:::

::: exercise exr:orn-inverse {level=2}
为梅沙尔金码给出一个规则，在有限片段上单次遍历，由$y$算出$x$。哪些比特仍未知？
:::

::: exercise exr:orn-graph {level=2}
设$\lambda$是标准空间上$(X, \mu, T)$与$(Y, \nu, S)$的连接，且$\varphi : X \to Y$关于$y = \varphi(x)$可测，对$\lambda$几乎所有的$(x, y)$成立。证明$\varphi$是因子映射，且$\lambda = \lambda_\varphi$。若另有可测的$\psi$，使得$x = \psi(y)$几乎必然成立，证明$\varphi$是同构。
:::

::: exercise exr:orn-one-sided {level=2}
证明$(\frac14, \frac14, \frac14, \frac14)$和$(\frac12, \frac18, \frac18, \frac18, \frac18)$的单边平移不同构。
:::

::: exercise exr:orn-algebra {level=3}
证明@prop:orn-measure-algebra的第2部分，两个方向。
:::

::: exercise exr:orn-rotations {level=3}
设$\gamma$是无理数。找出分别按$2\gamma$和$3\gamma$旋转的连接，它是遍历的，不是乘积，也不落在任一方向的映射图上。
:::

::: exercise exr:orn-positive {level=3}
对每个满足$H(\xi) > 0$的有限划分$\xi$，设$h_\mu(T, \xi) > 0$。证明$T$是弱混合的，且不用@thm:orn-rokhlin-sinai。证明每个因子也具有这一性质。
:::

::: exercise exr:orn-two-coins {level=3}
证明$(\frac12, \frac12)$的平移是$(\frac14, \frac14, \frac14, \frac14)$的平移的因子，反之不然。找出无穷多个这类因子映射，使其中任意两个给出的σ-代数$\varphi^{-1}\mathcal{C}$在零测集意义下互不相同。
:::

::: exercise exr:orn-k-order {level=3}
证明K-自同构对每一阶$k \ge 2$都是混合的（@def:wmx-order-k）。
:::

::: exercise exr:orn-roots {level=4 source=ornstein1970}
设$p$是有限集上的一个法则，且$n \ge 1$。利用@thm:orn-ornstein可证：$p$的平移具有$n$次根；即存在一个在测度为$1$的集合上定义的可逆映射$R$，该映射保持$p^{\mathbb{Z}}$，且满足$R^n = \sigma$。
:::

::: exercise exr:orn-finitary {level=4 source=keanesmorodinsky1979}
从$(A^{\mathbb{Z}}, \mu)$到$(B^{\mathbb{Z}}, \nu)$的因子映射$\varphi$是*有限可依赖的*，若对几乎每个$x$，存在$n$，使得对几乎所有满足$x'_i = x_i$的$x'$（其中$\lvert i \rvert \le n$），有$\varphi(x')_0 = \varphi(x)_0$。设$W(x)$是最小的这种$n$。

1. 证明梅沙尔金码及其逆码是有限型的，其中$\mathbb{P}(W > n) = \frac12 u_n$对应于$n \ge 1$。$W$的均值是多少？
2. 证明有限型因子映射的复合与乘积仍是有限型的。
3. 找出一个具有$25$个符号的法则，使其平移与$16$个符号上的均匀法则的平移同构，且同构由有限型映射给出，其逆也是有限型的。
:::

::: exercise exr:orn-million {level=2 compute=true}
用@sec:orn-computing的程序生成$10^6$个随机符号。将像中长度为$3$的$125$个词的频率与乘积法则进行比较。
:::

::: exercise exr:orn-trans {level=2 lean=true}
在 Lean 中定义两个系统通过两个几乎处处互为逆映射的映射是同构的。证明这种关系是传递的。
:::

## 谈谈它

两位朋友共用梅沙尔金的词典。一人发送一段无限文本的像。读者必须等待多久才能收到第一个比特？

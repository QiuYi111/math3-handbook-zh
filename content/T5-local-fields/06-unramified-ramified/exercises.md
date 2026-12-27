---
title: 练习
---

::: exercise exr:lunr-zeta-eight {level=1}
求 $\mathbb{Q}_p(\zeta_8)$ 的 $e$ 和 $f$，其中 $p = 2, 3, 7$ 和 $17$。
:::

::: exercise exr:lunr-sqrt-three {level=1}
证明 $3 + \sqrt3$ 是 $\mathbb{Q}_2(\sqrt3)$ 的一个一致化元，并求它的艾森斯坦多项式。然后把 $2 = u(3 + \sqrt3)^2$ 写成单位 $u$ 的形式。
:::

::: exercise exr:lunr-seven {level=1}
对于 $d = -1, 3, 5, 7, 14, 50, 98$，域 $\mathbb{Q}_7(\sqrt d)$ 中哪些是分歧的，哪些是次数为 $2$ 的未分歧扩张，哪些等于 $\mathbb{Q}_7$？其中哪些彼此相同？
:::

::: exercise exr:lunr-five {level=1}
求最小的整数 $d > 0$，使得 $\mathbb{Q}_5(\sqrt d)$ 是 $\mathbb{Q}_5$ 的未分歧二次扩张。把阶为 $3$ 的单位根写成形式 $a + b\sqrt d$，其中 $a, b \in \mathbb{Z}_5$，并计算 $a$ 和 $b$ 模 $25$。
:::

::: exercise exr:lunr-zeta-twelve {level=2}
求 $\mathbb{Q}_p(\zeta_{12})$ 的 $e$ 和 $f$，其中 $p = 2, 3$ 和 $5$。然后把 $\Phi_{12}(x) = x^4 - x^2 + 1$ 在 $\mathbb{Q}_5$ 上分解因式。
:::

::: exercise exr:lunr-cyclotomic-norm {level=2}
1. 设 $\zeta$ 是阶为 $p^n$ 的单位根，且 $1 \leq m \leq n$。证明 $1 - \zeta$ 从 $\mathbb{Q}_p(\zeta)$ 到 $\mathbb{Q}_p(\zeta_{p^m})$ 的范数是 $1 - \zeta^{p^{n - m}}$。
2. 设 $m$ 能被两个不同的素数整除，并设 $\zeta \in \bar{\mathbb{Q}}_p$ 是阶为 $m$ 的单位根。证明 $1 - \zeta$ 是单位。
:::

::: exercise exr:lunr-coprime-roles {level=2}
设$K$是完备的，带有离散赋值。设$L/K$是次数为$n$的全分歧扩张，$M/K$是次数为$r$的非分歧扩张，二者都在$\bar K$中。证明$L \cap M = K$、$[LM : K] = nr$、$LM/M$是全分歧的，且$LM/L$是非分歧的。
:::

::: exercise exr:lunr-cubic-seven {level=2}
证明 $x^3 - 2$ 和 $x^3 - 5$ 定义了 $\mathbb{Q}_7$ 的同一个扩张，并把 $\sqrt[3]5$ 用 $\sqrt[3]2$ 表示出来。$x^3 - 7$ 和 $x^3 - 14$ 定义的是同一个扩张吗？$\mathbb{Q}_7$ 有多少个次数为 $3$ 的扩张？
:::

::: exercise exr:lunr-quartic-five {level=2}
列出 $\mathbb{Q}_5$ 在 $\bar{\mathbb{Q}}_5$ 中所有次数为 $4$ 的全分歧扩张。证明它们都是伽罗瓦扩张，并且是循环的。哪些包含 $\sqrt5$？哪一个等于 $\mathbb{Q}_5(\zeta_5)$？
:::

::: exercise exr:lunr-hidden-part {level=2}
1. 求 $\mathbb{Q}_3$ 在 $\mathbb{Q}_3(\sqrt3, \sqrt{-3})$ 中、以及 $\mathbb{Q}_2$ 在 $\mathbb{Q}_2(\sqrt3, \sqrt7)$ 中的最大未分歧扩张。
2. 设 $K$ 是剩余特征为奇数的局部域。证明两个不同的分歧二次扩张的复合总是满足 $e = f = 2$。对于 $K = \mathbb{Q}_2$ 也成立吗？
:::

::: exercise exr:lunr-count-tame {level=3}
设 $n$ 与 $p$ 互素。证明 $\bar{\mathbb{Q}}_p$ 中恰好有 $\sigma(n)$ 个 $\mathbb{Q}_p$ 的扩张，次数为 $n$，其中 $\sigma(n)$ 是 $n$ 的所有正因数之和。
:::

::: exercise exr:lunr-tame-splitting {level=3}
设 $K$ 是局部域，其剩余域有 $q$ 个元素；设 $e$ 与 $q$ 互素；设 $r$ 是 $q$ 在 $(\mathbb{Z}/e)^\times$ 中的阶。设 $M$ 是 $x^e - \pi$ 的分裂域。

1. 证明 $\operatorname{Gal}(M/K)$ 有 $er$ 个元素，并且同构于 $\mathbb{Z}/e$ 到自身的映射 $j \mapsto cj + b$ 所构成的群，其中 $b \in \mathbb{Z}/e$，$c$ 是 $q$ 的幂。
2. 这个群在什么情况下是阿贝尔群？
:::

::: exercise exr:lunr-not-complete {level=3}
设 $K$ 是局部域。用贝尔纲定理证明 $K^{ur}$ 不完备。
:::

::: exercise exr:lunr-degree-p {level=3}
设 $p$ 是奇素数。证明 $\mathbb{Q}_p(\zeta_{p^2})$ 中恰好有一个次数为 $p$ 的 $\mathbb{Q}_p$ 的扩张，并且它是全分歧的。求 $p = 3$ 的一个艾森斯坦多项式，并计算 $d(L)$。
:::

::: exercise exr:lunr-mass-tame {level=3}
设$K$为局部域，其剩余域中含有$q$个元素，且$n$与$q$互素。设$g(x)$为次数为$n$的艾森斯坦多项式，常数项为$a_0$。

1. 证明：$g(x)$的一个根生成的域与$K(\sqrt[n]{-a_0})$同构。
2. 证明每个类所占份额的公式 @eq:lunr-share，以及这个 $n$ 的公式 @thm:lunr-mass。
:::

::: exercise exr:lunr-mass-two {level=4 source=serre1978}
证明 $n = 2$ 的质量公式，以及每个特征为 $0$ 的局部域 $K$ 的质量公式。当剩余特征为 $2$ 时，设 $e = v_K(2)$，然后按如下步骤进行。

1. 设$u$为单位。计算$d(L)$，其中$L = K(\sqrt{\pi u})$成立。
2. 设 $c = 1 + \pi^{2j + 1}u$ 有一个单位 $u$ 和 $0 \leq j < e$。证明 $K(\sqrt c)$ 是完全分岔的，且具有 $d(L) = 2(e - j)$。
3. 设$G_i$是$U_K^{(i)}$在$U_K/U_K^2$中的像。证明对$0 \leq j < e$，$G_{2j} = G_{2j + 1}$和$[G_{2j + 1} : G_{2j + 2}] = q$成立。证明$G_{2e}$有两个元素。统计每一步的类数，并计算总和。
:::

::: exercise exr:lunr-compute-cubic {level=2 compute=true}
编写一个用于@alg:lunr-roots的程序，或使用相关软件包。列出$\mathbb{Q}_2$、$\mathbb{Q}_3$和$\mathbb{Q}_5$的全部完全分岔三次扩张，并验证质量公式。对这些$p$，$\bar{\mathbb{Q}}_p$中有多少个次数为$3$的子域？再对$\mathbb{Q}_2$的全部完全分岔四次扩张做同样的操作。
:::

::: exercise exr:lunr-lean-cube-roots {level=2 lean=true}
在 Lean 中证明$x^2 + x + 1$在$\mathbb{Q}_2$上不可约。然后证明其根生成无分歧二次扩张。
:::

::: lean exr:lunr-lean-cube-roots
:::

## 讨论一下

- 取$\mathbb{Q}_2$在@fig:lunr-opening中的七个二次扩张。你认为哪一个最简单？为什么？将你的答案与$\mathbb{Q}(\sqrt5)$和$\mathbb{Q}(i)$比较，其中$2$是不分裂且分歧的。
- 一个朋友说“无分歧”就是“没意思”。给出两条反驳理由：一条用单位根，一条用范数。
- 在$\mathbb{Q}$上存在无穷多个二次域，在$\mathbb{Q}_p$上却只有有限多个。$\mathbb{Q}_p$的什么性质造成了这一差别？@thm:lunr-finitely-many的证明在哪里用到了这一性质？
- *讲一讲。*用五分钟说明如何从一个艾森斯坦多项式读出$e$。用$\mathbb{Q}_2$上的$x^3 - 2$，并配一张图，让听众自己测试一个多项式。
- 项目：为$\mathbb{Q}_3$的每个次数不超过$3$的扩张做一张卡片。在卡片上写出一个多项式、$e$、$f$、$d(L)$以及自同构的个数。用不同的方式给卡片排序，并用它们检验质量公式。

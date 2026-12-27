---
title: 投射模
---

## 提升性质

::: definition def:proj-projective (投射模)
一个左 $R$-模 $P$ 是一个 **投射模**，当且仅当对于每一个左 $R$-模的满同态 $p: M \to N$ 和每一个同态 $f: P \to N$，都存在一个同态 $g: P \to M$，使得 $pg = f$ 成立。
:::

::: lean def:proj-projective
:::

由@lem:proj-free-lift可知，每个自由模都是投射模。一般来说提升不唯一，而定义只要求存在一个提升。要证明一个模不是投射模，只需给出一个满射和一个没有提升的映射。模$\mathbb{Z}/2$作为$\mathbb{Z}$上的模，就是一个这样的例子（@fig:proj-opening）：若把$\mathbb{Z}/2$的恒等映射沿$\mathbb{Z} \to \mathbb{Z}/2$提升，就会得到一个同态$g: \mathbb{Z}/2 \to \mathbb{Z}$满足$g(1) \neq 0$，但$2g(1) = g(0) = 0$迫使$g(1) = 0$。

## 一个定义的四种形式

::: theorem thm:proj-equivalent (射影的四种形式)
对于一个左 $R$-模 $P$，下列条件等价。

1. $P$是射影的。
2. 每一个短正合序列$0 \to K \to M \xrightarrow{p} P \to 0$都分裂。
3. $P$是自由模的直和项：存在一个自由模$F$和一个模$Q$，使得$F \cong P \oplus Q$。
4. 存在一个自由模 $F$ 和一个幂等元 $e \in \operatorname{End}_R(F)$ 满足 $P \cong eF$。

如果$P$由$n$个元素生成，那么3和4中的$F$可以是$R^n$。
:::

::: proof
1 推出 2。把$P$的恒等映射沿$p$提升，得到$s: P \to M$满足$ps = \mathrm{id}_P$，于是该序列分裂（依据@thm:modh-split；由第 2 章可知它对任意环都成立）。

2 推出 3。选取从自由模出发的满射$p: F \to P$；若$P$由$n$个元素生成，可取$F = R^n$。由 2，序列$0 \to \ker p \to F \to P \to 0$分裂，因此$F \cong P \oplus \ker p$。

3 推出 1。设$i: P \to F$和$\pi: F \to P$分别为直和的包含映射和投影映射，于是有$\pi i = \mathrm{id}_P$。设$p: M \to N$是满射，且$f: P \to N$。由@lem:proj-free-lift，映射$f\pi: F \to N$可提升为$h: F \to M$，满足$ph = f\pi$。于是$g = hi$满足$pg = phi = f\pi i = f$。

3 和 4 由@thm:lmod-summands-idempotents等价。分解$F = P \oplus Q$给出沿$Q$到$P$上的投影$e$，它是一个幂等元，满足$eF = P$。幂等元$e$给出$F = eF \oplus (1 - e)F$。
:::

::: lean thm:proj-equivalent
:::

每种形式各有用途。第一种是定义，有了一个映射时就用它来检验。第二种说明：到投射模上的满射总有一个截面。第三种用来给出例子，第四种把有限生成的投射模化为一个方阵$e$，满足$e^2 = e$，@sec:proj-idempotents就用它来计算。

第二种形式也说明了@sec:proj-free末尾的结论。序列$0 \to 2\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$不分裂，因此$\mathbb{Z}/2$作为$\mathbb{Z}$上的模不是投射模。序列$0 \to Se_{22} \to S \to k^2 \to 0$在$S = M_2(k)$上分裂，而在@sec:proj-examples中，列模$k^2$是投射模。

::: pitfall pit:proj-sub-quotient (子模与商模)
投射模的子模或商模未必是投射模。环$\mathbb{Z}/4$作为自身的模是自由的，但它的子模$2\mathbb{Z}/4\mathbb{Z} \cong \mathbb{Z}/2$作为$\mathbb{Z}/4$上的模不是投射模（@exr:proj-z2-z4）。每个模都是某个自由模的商模，所以商模可以是任何模。由形式 3，只有直和项才是安全的。
:::

## 投射模的和

::: proposition prop:proj-direct-sum (直和)
左$R$-模的直和$P = \bigoplus_{i \in I} P_i$是投射模，当且仅当每个$P_i$都是投射模。
:::

::: proof
假设每个$P_i$都是投射模。设$p: M \to N$是满射，且$f: P \to N$。对每个$i$，$f$在$P_i$上的限制$f_i$可提升为$g_i: P_i \to M$，满足$pg_i = f_i$。从直和出发的同态可由各直和项上的同态任意指定，因此存在$g: P \to M$，它在每个$P_i$上限制为$g_i$。则$pg$和$f$在每个$P_i$上一致，所以$pg = f$。

反之，假设$P$是投射模，且固定$j$。由形式3，$P \oplus Q = F$与$F$自由。则$P_j \oplus \bigl(\bigoplus_{i \neq j} P_i \oplus Q\bigr) = F$，所以$P_j$是$F$的直和因子，且由形式3知其为投射模。
:::

::: lean prop:proj-direct-sum
:::

特别地，投射模的直和项是投射模；当$P$和$Q$都是投射模时，$P \oplus Q$也是投射模。指标集$I$可以是无限的。不是有限生成的投射模是无限秩自由模的直和项。

::: check chk:proj-lifting
1. 用@thm:proj-equivalent的形式 2 证明$\mathbb{Z}/3$作为$\mathbb{Z}$上的模不是投射模。
2. 设$P$和$Q$为模，且$P \oplus Q$是自由模。证明$Q$是投射模。
3. 在域 $k$ 上，为什么每个 $k$-模都是投射的？
:::

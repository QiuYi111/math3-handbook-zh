---
title: 无和集
---

整数集合$A$称为无和的，如果不存在$x, y \in A$使$x + y \in A$成立，其中允许$x = y$。对任意整数集合，我们都用D1（@def:sum-free）中的定义。D1用无和集证明了舒尔定理：当$N$很大时，数$1, \dots, N$不能分成$r$个无和集（@thm:schur）。给定$n$个非零整数，它们一定包含多大的无和子集？

数$1, \dots, n$中包含由大于$n/2$的数组成的无和集，大约占一半。对任意集合，乘以一个随机倍数会把它移到模素数下的一个无和区间中。

## 中间三分之一

设$p = 3k + 2$是素数，$C = \{k + 1, \dots, 2k + 1\}$是模$p$的$k + 1$个剩余类组成的集合。$C$中两个元素的和介于$2k + 2$和$4k + 2$之间。模$p$时，数$2k + 2, \dots, 3k + 1$都在$2k + 1$之上，数$3k + 2$变为$0$，数$3k + 3, \dots, 4k + 2$变为$1, \dots, k$。它们都不在$C$中。因此$C$模$p$是无和的：不存在使$x + y \equiv z \pmod p$成立的$x, y \in C$，其中$z \in C$。

集合$C$包含$3k + 1$个非零剩余类中的$k + 1$个，略多于三分之一。

## 定理

::: theorem thm:fmm-sum-free (Erdős) {lean="none: 证明把集合嵌入`ℤ/p`中，其中 `p ≡ 2 (mod 3)`)` and averages; the proof is long"}
任意由$n$个非零整数组成的集合$B$，都包含一个元素个数多于$n/3$的无和子集。
:::

::: proof
首先我们找到一个素数 $p \equiv 2 \pmod 3$，使得对所有 $b \in B$都有 $p > |b|$。设 $M = \max_{b \in B} |b|$和 $N = 3 \cdot M! - 1$。则有 $N > 1$，且没有素数 $q \le M$能整除 $N$，因为 $q$整除 $M!$。此外，$3$也不能整除 $N$。若 $N$的所有素因子都是 $\equiv 1 \pmod 3$，则有 $N \equiv 1 \pmod 3$；但 $N \equiv 2 \pmod 3$成立。因此，$N$的某个素因子 $p$满足 $p \equiv 2 \pmod 3$和 $p > M$。写成 $p = 3k + 2$，并令 $C$为上方的中三分之一部分。

从$\{1, \dots, p - 1\}$中均匀地选取$x$。固定$b \in B$。因为$0 < |b| < p$，所以$b$的剩余类非零，且$x \mapsto xb$是模$p$所有非零剩余类之间的双射。因此$xb$的剩余类在它们中均匀分布，于是
$$
\mathbb{P}(xb \bmod p \in C) = \frac{k + 1}{3k + 1} > \frac13.
$$
设 $A_x = \{b \in B : xb \bmod p \in C\}$。由 @eq:fmm-mean-count，
$$
\mathbb{E}|A_x| = \sum_{b \in B} \mathbb{P}(xb \bmod p \in C) = n \, \frac{k + 1}{3k + 1} > \frac{n}{3},
$$
并且由@prop:dp-first-moment可知，某些$x$具有$|A_x| \ge \mathbb{E}|A_x| > n/3$。

集合$A_x$是和自由的。如果$b, b', b'' \in A_x$含有$b + b' = b''$，那么就会有$xb + xb' \equiv xb'' \pmod p$，其中$C$中的三个剩余类。这不可能，因为$C$在模$p$下是和自由的。
:::

@fig:fmm-sum-free展示了证明如何在六个数上发挥作用。

::: figure fig:fmm-sum-free {fig=d4-fmm-sum-free width=0.95}
对$B = \{2, 3, 5, 7, 11, 13\}$取随机倍数，其中$p = 17 = 3 \cdot 5 + 2$，中间三分之一为$C = \{6, \dots, 11\}$。(a) 模17的剩余类$2b$画在圆周上，$C$画成一段粗弧。其中三个，$6$、$10$和$9$，落在$C$中；它们来自无和集$\{3, 5, 13\}$。(b) 对每个$x = 1, \dots, 16$，满足$xb \bmod 17 \in C$的$b \in B$的个数。对$x$取平均，用虚线表示，为$6 \cdot 6/16 = 2.25$，高于点线标出的$n/3 = 2$。
:::

证明在模 $p$下成立，并最终回到整数。整数之间的关系 $b + b' = b''$在模 $p$下保持不变，但模 $p$下的关系未必来自整数间的某个关系。素数使 $x \mapsto xb$成为非零剩余类的一个双射，因此每个 $b$以相同概率落入 $C$。

## 常数 $1/3$

布尔甘利用傅里叶分析把界改进为$(n + 2)/3$，但常数$1/3$无法再提高。

::: remark rem:fmm-sum-free-sharp
对每个$\varepsilon > 0$和每个足够大的$n$，都存在一个由$n$个正整数组成的集合，其最大无和子集的元素个数少于$(1/3 + \varepsilon) n$[@eberhard2014]。因此$1/3$是@thm:fmm-sum-free中的最佳常数。
:::

::: check chk:fmm-sum-free
1. 找出$\{1, 2, 3, 4\}$的一个含多于$4/3$个元素的无和子集。
2. 为什么$C = \{2, 3\}$模5是无和的？
3. 在@fig:fmm-sum-free中，当$x = 1$时，$B$中哪些数落在$C$中？
:::

---
title: 目标
---

主定理的一个方向很简单：可以通过搜索来解多项式方程。本节证明这一方向，陈述其逆命题，并说明这些推论使逆命题的证明值得一做。

## 丢番图集是 c.e. 集。

::: theorem thm:mrdp-ce (丢番图集是 c.e. 集。) {lean="none: Mathlib has no proof that Diophantine sets are computably enumerable"}
每个丢番图集$S \subseteq \mathbb{N}^n$都是 c.e. 集。
:::

::: proof
设$p(a, x) = 0$定义$S$。关系$p(a, x) = 0$是可判定的：计算$p$。所以$S$是可判定关系的投影，由@prop:cenum-projection（借助配对函数@alg:rgm-pair）可知它是 c.e. 集。
:::

程序可以靠搜索不断扩大的方框，直接列出$S$。

::: algorithm alg:mrdp-search (列出丢番图集)
输入：多项式$p(a, x_1, \dots, x_k)$和界限$H$。

1. 对$h = 0, 1, \dots, H$：对每个满足$\max(a, x_1, \dots, x_k) = h$的元组$(a, x)$，若$p(a, x) = 0$且$a$尚未列出，就列出$a$。
:::

```go file=examples/F5/dioph/search.go region=search
for h := 0; h <= H; h++ {
    forTuples(v, h, 0, false, func() { // max(a, x) = h
        if !seen[v[0]] && e.Zero(v[0], v[1:]) {
            seen[v[0]] = true
            out = append(out, v[0])
        }
    })
}
```

每个$a \in S$只要对$p(a, x) = 0$的某个解$x$有$H$达到$\max(a, x_1, \dots, x_k)$，就会被列出一次，因此不加界限时，该搜索会列出$S$。该测试在$H = 30$下运行`Search`，检验合数的方程以及@sec:mrdp-problem中非平方数的方程，找出不超过$30$的$19$个合数和$25$个非平方数。

## MRDP定理

::: theorem thm:mrdp-mrdp (马蒂亚谢维奇、罗宾逊、戴维斯、普特南) {lean="none: the proof needs the arithmetization of runs and the bounded quantifier theorem, which this library has not stated yet"}
集合$S \subseteq \mathbb{N}^n$是丢番图集当且仅当它是 c.e. 集。
:::

这就是**MRDP定理**。一个方向是@thm:mrdp-ce，另一个方向由@sec:mrdp-theorem证明。它加强了@thm:ginc-ce-sigma-one：c.e. 集可由一个多项式方程定义，完全不需要有界量词。我们现在给出四个推论。

::: theorem thm:mrdp-tenth (希尔伯特第十问题不可解) {lean="none: the proof needs the theorem of Matiyasevich, Robinson, Davis and Putnam, which this library has not stated yet"}
不存在算法能对整系数多项式$p(x_1, \dots, x_k)$判断$p = 0$是否在$\mathbb{N}^k$中有解。也不存在算法能判断它是否在$\mathbb{Z}^k$中有解。
:::

::: proof
$K$是 c.e. 集（@prop:cenum-k-ce），所以由@thm:mrdp-mrdp知，存在$p(a, x)$，使得$e \in K$成立当且仅当$p(e, x) = 0$在$\mathbb{N}$中有解。把$\mathbb{N}$上希尔伯特问题的方法用于$p(e, x)$，就能判定$K$，这与@thm:halt-halting矛盾。由@sec:mrdp-problem的归约，这可以推广到$\mathbb{Z}$。
:::

这个证明给出了更多：存在一个多项式$p(e, x)$，使得给定$e$后，不存在算法能判定$p(e, x) = 0$是否有解。

一个多项式$U(e, a, x_1, \dots, x_\nu)$是**全称丢番图方程**，如果对$e = 0, 1, 2, \dots$而言，集合$\{ a : U(e, a, x) = 0 \text{ for some } x \}$恰好是$\mathbb{N}$的每一个丢番图子集。这样的方程存在。关系$\{ (e, a) : P_e \text{ halts on } a \}$由@thm:halt-universal可知是可枚举的，因此由@thm:mrdp-mrdp可知，它能被某个$U(e, a, x) = 0$定义，其在$e$处的截面是$W_e$。所以每个$W_e$都是丢番图的。每个丢番图集合都由@thm:mrdp-ce可知是可枚举的，因此它是$W_e$对于某个$e$。马蒂亚谢维奇于1975年证明，$\nu = 9$个未知数就足够了，代价是极高的次数[@matiyasevich1993]。琼斯将这类方程具体写出，其中包括一个有$9$个未知数的方程，以及一个次数为$4$、有$58$个未知数的方程[@jones1982]。

::: proposition prop:mrdp-primes (一个关于质数的多项式) {lean="none: the proof needs the Diophantine form of factorials, which this library has not stated yet"}
存在一个整数系数的多项式$q(x_1, \dots, x_k)$，它在$\mathbb{N}^k$上的正值恰好是所有的素数。
:::

::: proof
质数集是可判定的，因而是 c.e. 的。由@thm:mrdp-mrdp知，存在$p$，使得$a$是质数当且仅当存在$x$使$p(a, x) = 0$成立。令$q(a, x) = a \, (1 - p(a, x)^2)$。在$p(a, x) = 0$处，$q = a$是质数。在其他处，$p^2 \ge 1$且$q \le 0$。
:::

这个诀窍是普特南提出的@putnam1960。琼斯、佐藤、和田与维恩写出了这样的多项式@jones1976。它有$26$个未知数$a, \dots, z$，次数为$25$，形式为$(k + 2)(1 - \alpha_1^2 - \cdots - \alpha_{14}^2)$，其中$\alpha_1 = 0, \dots, \alpha_{14} = 0$是$14$个关于@fig:mrdp-primes的方程。当其他$25$个未知数取某些值时，当且仅当$k + 2$是质数时这些方程成立。

::: figure fig:mrdp-primes {fig=f5-mrdp-primes width=1.0}
琼斯、佐藤、和田与维恩的$14$个方程。未知数$k$固定，当且仅当全部$14$个方程在其余未知数下有公共解时，$k + 2$是质数。以彩色标出的方程$4$至$8$及$10$具有@sec:mrdp-pell所述的佩尔形式$D y^2 + 1 - x^2 = 0$；方程$12$至$14$是属于@prop:mrdp-congruences第3部分所述形式的同余式。
:::

最后一个推论关于证明。存在一个多项式$p(x_1, \dots, x_k)$，使得$p = 0$在$\mathbb{N}$中无解，而$\mathsf{PA}$不能证明说这件事的命题$\forall x \, \neg (p^+(x) = p^-(x))$，其中$p = p^+ - p^-$。取$p(e, x)$对应$K$，如@thm:mrdp-tenth的证明中那样。使$\mathsf{PA}$证明$\forall x \, \neg (p^+(\bar{e}, x) = p^-(\bar{e}, x))$的那些$e$组成的集合$T$，由@thm:cenum-theories可知是 c.e. 的。$\mathsf{PA}$在$\mathfrak{N}$中为真，所以$T \subseteq \overline{K}$。因为$\overline{K}$不是 c.e. 集（@prop:cenum-k-ce），所以存在$e \in \overline{K}$不在$T$中。

困难方向的证明分四步（@fig:mrdp-opening）。@sec:mrdp-pell研究$x^2 - (a^2 - 1) y^2 = 1$的解。@sec:mrdp-exponential利用这些解证明$m = n^k$是丢番图集。@sec:mrdp-bounded消去有界的全称量词，@sec:mrdp-theorem把各步合在一起。

::: check chk:mrdp-goal
1. 一个丢番图集的补集总是丢番图集吗？
2. 在兰兰的技巧中，为什么$q$含有因子$a$？
3. 在证明@thm:mrdp-tenth时，为何只需考虑$\mathbb{N}$中的解？
:::

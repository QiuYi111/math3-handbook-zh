---
title: 用途
---

寻找一个素数 $p$，使得其中任何一个数 $-1$、$3$ 和 $5$ 都不是该素数模下的平方数。这样的素数有 $7$、$43$、$67$、$103$ 和 $127$。它们都是 $\equiv 7$ 或 $43 \pmod{60}$。互反律将关于模 $p$ 下平方的问题转化为关于 $p$ 类（@fig:anpr-symbols）的问题。

## 规定符号

::: proposition prop:anpr-prescribed-symbols (具有给定勒让德符号的素数)
设$\ell_1, \dots, \ell_r$为不同的质数，设$\varepsilon_0, \varepsilon_1, \dots, \varepsilon_r$为符号，且设$Q = 4 \ell_1 \cdots \ell_r$。质数$p \nmid Q$满足
$$ \Big( \frac{-1}{p} \Big) = \varepsilon_0 , \qquad \Big( \frac{\ell_i}{p} \Big) = \varepsilon_i \quad (1 \le i \le r) $$ {#eq:anpr-symbols}
当且仅当它属于某个特定的 $\frac{\varphi(Q)}{2^{r + 1}}$ 类模 $Q$，且这些类与 $Q$ 互素时成立。因此，存在无穷多个这样的素数，它们在所有素数中的比例趋近于 $\frac{1}{2^{r + 1}}$。
:::

::: proof
$-1$和$2$的符号。第一个条件表示$p \equiv \varepsilon_0 \pmod 4$。这是模4的四个单位中的一个类。如果2是$\ell_i$之一，则$8 \mid Q$。根据补充定理（@thm:qres-supplements），$-1$和$2$的符号对是$(1, 1)$、$(-1, -1)$、$(1, -1)$和$(-1, 1)$，对应于$p \equiv 1, 3, 5, 7 \pmod 8$。因此，两个条件仅留下模8的四个单位中的一个类。

奇数的符号$\ell$。根据互反律（@thm:rcp-reciprocity）
$$ \Big( \frac{\ell}{p} \Big) = \Big( \frac p\ell \Big) (-1)^{\frac{\ell - 1}{2} \cdot \frac{p - 1}{2}} = \Big( \frac p\ell \Big) \varepsilon_0^{(\ell - 1)/2} . $$
所以该条件使$\big( \frac p\ell \big)$取得固定值。由@prop:qres-half可知，剩下$\frac{\ell - 1}{2}$个$\ell - 1$单位模$\ell$。

*共同讨论。* 数字$Q$是$4$或$8$与奇数$\ell_i$的乘积。根据中国剩余定理（@thm:zn-crt-map），模$Q$的单位构成这些因数的单位系统的组合。每个$r + 1$个条件保留其中一半。因此剩下$\frac{\varphi(Q)}{2^{r + 1}}$个类。这个数目至少为1，且@thm:anpr-dirichlet说明每个类中包含无穷多个素数。由@thm:anpr-prime-number可知，每个类占有份额$\frac{1}{\varphi(Q)}$。
:::

::: figure fig:anpr-symbols {fig=t3-anpr-symbols width=0.95}
模60的16个单位，每列对应一个。三行显示类中素数对应的符号：$-1$、$3$和$5$；$1$为实心方块，$-1$为空白方块。每个8种模式出现在两列中。
:::

7班和43班有三个空格，1班和49班有三个实心格。这些最后班级中的第一个质数是61，确实如此，$11^2 \equiv -1$、$8^2 \equiv 3$和$26^2 \equiv 5 \pmod{61}$。

## 模所有素数的平方数

10 是模 3、13、31、37、41 和 43 的平方数。如果一个数是每一个素数模下的平方数，它必定是平方数吗？

::: corollary cor:anpr-squares (平方数的本地检验方法)
设$n$为一个整数。

1. 如果$n$对所有素数$p$都是模$p$的平方，且仅有有限个例外，则$n$是平方。
2. 如果 $n$ 不是平方数，则对一半的素数有 $\big( \frac np \big) = -1$：这样的 $p \le x$ 的个数除以 $\pi(x)$ 趋于 $\frac12$。
:::

::: proof
第一部分由第二部分推出，0 是一个平方数。因此，设 $n$ 为一个不是平方数的整数。将 $n = \pm m^2 \ell_1 \cdots \ell_r$ 写成 $m \ge 1$ 和 $\ell_i$、$r \ge 0$ 的不同质因数的乘积。由于 $n$ 不是平方数，其符号为 $-$ 或 $r \ge 1$。

设$p$为一个不整除$2n$的素数。设$\varepsilon_0$为$-1$的符号，设$\varepsilon_i$为$\ell_i$的符号。则$\big( \frac np \big)$是某些符号$\varepsilon_0, \dots, \varepsilon_r$的乘积：所有$\varepsilon_i$中满足$i \ge 1$的，以及当$n < 0$成立时的$\varepsilon_0$。至少有一个符号出现在这个乘积中。因此，在一半的$2^{r + 1}$种符号选择中，该乘积为$-1$：只要改变其中一个出现的符号，乘积就会改变。由@prop:anpr-prescribed-symbols知，每种选择中的素数都具有份额$\frac{1}{2^{r + 1}}$。具有乘积$-1$的$2^r$种选择共同拥有份额$\frac12$。
:::

::: example ex:anpr-ten (数字10)
这里 $n = 2 \cdot 5$，以及 $\big( \frac{10}{p} \big) = 1$ 对于 $p \equiv \pm 1, \pm 3, \pm 9, \pm 13 \pmod{40}$。这些是 16 个模 40 的单位中的 8 个。到 $10^6$ 为止，除了 2 和 5 之外还有 $78\,496$ 个素数，其中 10 是 $39\,223$ 个它们的平方剩余。一半是 $39\,248$。
:::

对于多项式的乘积，这个推论不成立：$(X^2 + 1)(X^2 - 2)(X^2 + 2)$在每一个素数模下都有根，但没有有理根（@exr:anpr-local-root）。

## 一个更大的定理

任取整系数多项式$f$，问：对哪些素数$p$，它在模$p$下能分解为一次因子的乘积？不考虑有限多个素数。那么对$X^2 - n$，答案取决于$p$模$4n$的同余类；而对$X^3 - 2$，没有哪个模数能决定答案。切博塔廖夫定理对每个$f$都回答了这个问题；对$X^q - 1$，这样的素数正是满足$p \equiv 1 \pmod q$的素数。A5 卷给出了该定理，但没有证明。

::: check chk:anpr-uses
1. 找出最小的素数$p$，使其满足$\big( \frac{-1}{p} \big) = 1$、$\big( \frac 2p \big) = -1$和$\big( \frac 3p \big) = -1$。
2. 对于哪些素数，$-3$是模$p$的平方？它们属于哪一类？
3. 为什么@cor:anpr-squares的第二部分需要@thm:anpr-prime-number，而不是仅需@thm:anpr-dirichlet？
:::

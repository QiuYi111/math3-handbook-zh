---
title: 练习
---

::: exercise exr:kolm-zeros {level=1}
证明：对于常数 $c$ 和所有 $n$，有 $C(0^n) \le \log_2(n + 1) + c$。计算 $C_D(0^{16})$。
:::

::: exercise exr:kolm-count-short {level=1}
有多少个字符串的长度小于$n$？有多少个字符串的长度不超过$n$？
:::

::: exercise exr:kolm-go-program {level=1}
写一个简短的Go程序，用它打印$(01)^{4096}$，也就是长度为$8192$的那个模式。把它的位长分别与$C_D$以及`compress/flate`中@sec:kolm-uses给出的上界作比较。为什么这三个上界描述的都是$C$，并且它们之间只差常数因子？
:::

::: exercise exr:kolm-reverse {level=1}
证明$C(x^R) \le C(x) + c$，其中$x^R$是$x$的倒序。由此推出$|C(x^R) - C(x)| \le c$。
:::

::: exercise exr:kolm-double {level=2}
证明：对于常数 $c$ 和所有 $x$，有 $C(xx) \le C(x) + c$。
:::

::: exercise exr:kolm-half {level=2}
证明：长度为$n$的字符串中，超过一半满足$C(x) \ge n - 1$。
:::

::: exercise exr:kolm-not-monotone {level=2}
证明$C$的长度不增长：存在字符串$x, y$，其具有$|x| < |y|$和$C(x) > C(y)$。
:::

::: exercise exr:kolm-prefix-code {level=2}
对每个数$n$，令$d(n) = \widehat{\ell} \, \mathrm{str}(n)$，其中$\ell = |\mathrm{str}(n)|$，而$\widehat{\ell}$是$\mathrm{str}(\ell)$的编码。证明这些字符串组成一个前缀无关集，并且$|d(n)| \le \log_2(n + 1) + 2 \log_2(\log_2(n + 1) + 1) + 1$。
:::

::: exercise exr:kolm-pair {level=2}
证明 $C(xy) \le C(x) + C(y) + 2 \log_2(C(x) + 1) + c$。
:::

::: exercise exr:kolm-k-upper {level=2}
证明 $K(x) \le |x| + 2 \log_2(|x| + 1) + c$。
:::

::: exercise exr:kolm-immune {level=3}
证明：没有无限的可枚举（c.e.）字符串集全部由不可压缩字符串构成。由此推出$\{ x : C(x) < |x| \}$是简单的（@def:tdeg-simple）。
:::

::: exercise exr:kolm-partial {level=3}
设$g$是从字符串到$\mathbb{N}$的偏可计算函数，在$g(x)$有定义时满足$g(x) \le C(x)$。证明$g$在其定义域上是有界的。
:::

::: exercise exr:kolm-kraft-converse {level=3}
设$\ell_0 \le \ell_1 \le \cdots$是可计算的，各项都是正整数，并且满足$\sum_i 2^{-\ell_i} \le 1$。构造一台前缀无关机$M$，使得对每个$i$都有$K_M(\mathrm{str}(i)) \le \ell_i$。使用@prop:grd-kraft中的构造。
:::

::: exercise exr:kolm-omega-degree {level=3}
设$A = \{ i : \omega_i = 1 \}$是$\Omega$中比特为$1$的位置组成的集合。证明$A \equiv_T K$（@def:ahier-turing-reducible）。
:::

::: exercise exr:kolm-kolmogorov1965 {level=4 source=kolmogorov1965}
阅读柯尔莫哥洛夫的论文。他比较了三种定义信息量的方法：组合的、概率的和算法的。陈述每种方法，并说明他为何更偏好第三种。
:::

::: exercise exr:kolm-chaitin1974 {level=4 source=chaitin1974}
阅读Chaitin的论文。他如何度量一个形式系统中的信息？他证明的是@thm:kolm-chaitin的哪种形式？把他的界限与正文中的常数$L_T$作比较。
:::

::: exercise exr:kolm-compute {level=2 compute=true}
使用 Go 包 `examples/F5/kolm`。

1. 对$n = 64$和$n = 8192$，分别在`Pattern(n)`、`PiBits(n)`和`Flips(n)`上运行`Upper`。哪个界限对哪个字符串更合适，为什么？
2. 对$n \le 16$和$c \le 4$运行`Count(n, c)`，并把每个计数与界限$2^{n - c} - 1$比较。对哪个$n$来说，`Count(n, 0)`为零？为什么？
3. 运行`OmegaStages(1024)`。在哪些阶段$\Omega_{H, s}$首次达到$3/4$和$7/8$？
:::

::: exercise exr:kolm-lean {level=2 lean=true}
在Lean中使用Mathlib，借助`Nat.geomSum_eq`对每个自然数`n`证明`∑ k ∈ Finset.range n, 2 ^ k < 2 ^ n`。这检验的是@thm:kolm-incompressible的哪一步？
:::

::: lean exr:kolm-lean
:::

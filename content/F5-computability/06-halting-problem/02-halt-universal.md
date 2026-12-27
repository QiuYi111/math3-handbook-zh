---
title: 通用程序
---

一台计算机运行存储在内存中的程序，这些程序以数据的形式被读取。图灵于1936年[@turing1937]观察到：如果一台机器获得另一台机器的表，那么这台机器就能完成后者的所有工作。本节将为寄存器机构建这样的程序，首先从第四章的正规形式出发，然后作为解释器来实现。

::: definition def:halt-universal (通用函数，通用程序)
对于$k \ge 1$，$k$个变量的**普遍函数**是部分函数
$$ \Phi_k(e, x_1, \dots, x_k) \simeq \varphi^{(k)}_e(x_1, \dots, x_k). $$
一个能计算$\Phi_k$的程序称为*通用程序*。我们把$\Phi$写作$\Phi_1$。
:::

::: lean def:halt-universal
:::

::: theorem thm:halt-universal (解释器)
对于每一个$k \ge 1$，通用函数$\Phi_k$都是可计算的。因此存在一个程序$U_k$，给定$e$和$x \in \mathbb{N}^k$时，恰好在$P_e$在$x$上停止时停止，并且输出相同的结果。
:::

::: proof
由@thm:murec-normal-form、$\Phi_k(e, x) \simeq U(\mu s \, [\, T_k(e, x, s) \,])$，结合$T_k$与$U$的原始递归函数；该输出函数$U$并非程序$U_k$。右边由原始递归函数$(e, x)$通过复合和一次最小化构造而成，因此是$k + 1$个自变量的偏递归函数（@def:murec-partial-recursive）。由@thm:murec-recursive-computable可知其可计算。
:::

::: lean thm:halt-universal
:::

一个通用程序也可以像计算机一样，逐条执行指令。

## 一位翻译员

寄存器 $R_0, R_1, \dots$ 和 $P_e$ 中存储的数值除了 $0$ 之外是有限的，因此解释器将它们全部保存在一个数值中。
$$ G = 2^{R_0} \, 3^{R_1} \, 5^{R_2} \cdots = \prod_{r \ge 0} p_{r + 1}^{R_r}, $$ {#eq:halt-registers}
以$p_1 = 2$中的质数从@exr:rgm-nth-prime开始计数，比第三章晚一位。由唯一分解定理，$G$决定了寄存器。指令$\mathrm{inc}(r)$将$G$乘以$p_{r + 1}$，当且仅当$p_{r + 1}$整除$G$时，执行$R_r > 0$，此时$\mathrm{dec}(r, j)$将$G$除以$p_{r + 1}$。

::: algorithm alg:halt-universal (通用程序)
1. $e$ 和 $x_1, \dots, x_k$；$G \leftarrow p_2^{x_1} \cdots p_{k + 1}^{x_k}$；$\ell \leftarrow 1$
2. 获取：$c \leftarrow \operatorname{entry}(e, \ell)$；如果$c = 0$，返回$2$在$G$中的指数
3. 如果$c$是奇数：$r \leftarrow (c - 1)/2$；$G \leftarrow G \cdot p_{r + 1}$；$\ell \leftarrow \ell + 1$；转到步骤2
4. 否则 $(r, j) \leftarrow (\pi_1(\tfrac{c - 2}{2}), \pi_2(\tfrac{c - 2}{2}))$；如果 $p_{r + 1}$ 整除 $G$，则 $G \leftarrow G / p_{r + 1}$ 和 $\ell \leftarrow \ell + 1$，否则 $\ell \leftarrow j$；转到 2
:::

第二步使用了$\operatorname{entry}(e, \ell) = 0$，当$\ell = 0$或$\ell$大于$e$的长度（@thm:rgm-sequence-coding）时。因此，一个测试覆盖了运行停止的三种情况：在$\mathrm{halt}$处，其编号为$0$，以及在低于$1$的指令号或超出末尾处。@fig:halt-universal绘制了循环。每次循环执行一步$P_e$，因此解释器为运行的每一步进行一轮循环，并额外多进行一轮以获取$0$。

::: figure fig:halt-universal {fig=f5-halt-universal width=1.0}
通用程序作为一个循环。它从$e$中获取指令$\ell$的编号$c$，对其进行解码，并根据指令应改变寄存器的情况修改$G$和$\ell$。当获取$0$时，循环结束，输出$R_0$被读出，作为$G$中$2$的指数。
:::

::: proof (由@thm:halt-universal，由译者)
@alg:halt-universal 每行是一个第一章的宏。@sec:rgm-coding 和 @sec:rgm-computable 的程序计算 $\operatorname{entry}$、$\pi_1$、$\pi_2$ 的乘积和商，@exr:rgm-nth-prime 计算第 $n$ 个素数。每个测试都是对 Rem 的调用后接一个 $\mathrm{dec}$。到 @prop:rgm-macro 时，宏程序展开为一个普通的寄存器程序。根据 $t$ 的归纳法，经过第 $t$ 轮后，$(\ell, G)$ 是指令编号，@eq:halt-registers 是运行 $P_e$ 在 $x$ 上的配置 $c_t$ 的代码。因此，循环恰好在程序停止时结束，此时 $R_0 = \varphi^{(k)}_e(x)$ 是 $2$ 的指数。
:::

Go函数`UniversalTrace`在大整数上执行@alg:halt-universal，@fig:halt-universal-trace在Add上以输入$1, 1$运行它。这个包的测试对每个$e < 3000$和$x \le 3$把它的结果与直接运行$P_e$的结果作比较。函数`UniversalMacro`把解释器写成一个宏程序，其展开$U_1$有$1234$条指令和$137$个寄存器。它很慢：在$P_{24}$上（它在至多$2$步内算出$x$的符号），$U_1$对$x = 3$需要$6460$步。

::: figure fig:halt-universal-trace {fig=f5-halt-universal-trace width=1.0}
运行加法指令的解释器是$1, 1$。每行代表一个阶段：指令编号$\ell$，从$e$中获取的数值$c$，该指令所表示的操作，以及该指令执行前的$G$，其中寄存器$R_0, R_1, R_2$由$G$所编码。加法指令的运行共需$8$步；第九个阶段从$c = 0$中获取并返回$2$，即$2$在$G = 4$中的指数。
:::

## 通用图灵机

一台**通用图灵机**是能计算通用函数的图灵机：在输入$1^e \sqcup 1^x$时，它恰好在$\varphi_e(x) \downarrow$时停止，并输出$\varphi_e(x)$。由@thm:turm-equivalence可知，$U_1$构成一个例子。图灵直接构建了他的通用机器，其运行的表被写在磁带上[@turing1937]。

Mathlib 声称 @thm:halt-universal 等于 `Nat.Partrec.Code.eval_part : Partrec₂ Nat.Partrec.Code.eval`：码的求值——一个关于码和输入的函数——本身是部分递归的。

::: check chk:halt-universal
1. $G$代表寄存器$R_0 = 2$、$R_1 = 0$、$R_2 = 1$的什么？$G = 90$指令编码哪些寄存器？
2. 解释器获取$c = 24$。它是哪条指令？当$G = 10$时，解释器会做什么？
3. 一个运行$t$步并停止的程序，解释器需要执行多少轮？
:::

---
title: 可计算枚举意味着 sigma-一
---

一个$\Sigma_1$公式$\exists y \, \varphi(x, y)$是一种搜索：尝试$y = 0, 1, 2, \dots$并每次决定$\varphi$。因此，每一个$\Sigma_1$集合都是可枚举的。本节证明其逆命题。它将寄存器程序的运行过程写成一个$\Sigma_1$公式，使用哥德尔的$\beta$函数对整个运行过程进行量化。

## 程序的图像

回想$\beta(c, d, i)$：$c$除以$1 + (i + 1) d$所得的余数（@def:inc-beta）。由@thm:inc-beta可知，每个有限序列都是某个$c$和$d$的$\beta(c, d, 0), \beta(c, d, 1), \dots$。F2写出了一个有界公式$B(c, d, i, w)$，它表示$w = \beta(c, d, i)$（@sec:inc-beta）。由于$\beta(c, d, i) \leq c$，对项的量化$\exists u$可以用$S(c)$来限定。

设$P$是一个寄存器程序，有$n$条指令和寄存器$0, \dots, m$，在输入$x_1, \dots, x_k$（其中$k \leq m$）上运行。一个格局是$m + 2$个数的序列：先是下一条指令的编号$\ell$，然后是各寄存器。令$b = m + 2$。运行$c_0, c_1, \dots, c_t$是一个长度为$b(t + 1)$的序列，其中格局$c_s$占据位置$bs, \dots, bs + m + 1$。@fig:ginc-beta展示了@prop:rgm-add的加法程序的这一序列。

::: figure fig:ginc-beta {fig=f5-ginc-beta width=1.0}
加法程序在$(2, 1)$上的运行，写成单个序列。这$12$个格局$c_0, \dots, c_{11}$各给出$5$项：下一条指令$\ell$和寄存器$R_0$至$R_3$。格局$c_s$从位置$5s$开始。这$60$项分别是$d = 59!$时的$\beta(c, d, i)$，以及一个占$4891$位的数（$c$）。
:::

::: algorithm alg:ginc-sigma-one (将程序翻译成$\Sigma_1$公式)
输入一个寄存器程序$P$和输入的数目$k$。输出一个$\Sigma_1$公式$\mathrm{Graph}_P(x_1, \dots, x_k, y)$。写出$B(i, u)$对应$B(c, d, i, u)$和$\ell(s)$，写出$R_r(s)$对应项$\bar{b} \cdot s$和$\bar{b} \cdot s + \overline{r + 1}$。

1. $\mathrm{Init}$是$B(\ell(0), \bar{1})$、$B(R_r(0), x_r)$对$1 \leq r \leq k$，以及$B(R_r(0), 0)$对另一$r$的合取。
2. 对于一条不是 halt 的指令$j$，$\mathrm{Step}_j(s)$是以下各项的合取：$B(\ell(s), \bar{j})$，$j$对其寄存器$r$和$\ell(S(s))$的作用，以及对每个满足$q \neq r$的寄存器所要求的$\exists u < S(c) \, (B(R_q(s), u) \wedge B(R_q(S(s)), u))$。
3. $\mathrm{inc}(r)$的影响是$B(\ell(S(s)), \overline{j + 1}) \wedge \exists u < S(c) \, (B(R_r(s), u) \wedge B(R_r(S(s)), S(u)))$。
4. $\mathrm{dec}(r, k')$的作用是$\exists u < S(c) \, \bigl(B(R_r(s), u) \wedge (Z \vee D)\bigr)$。其中，$Z$表示$u = 0 \wedge B(R_r(S(s)), 0) \wedge B(\ell(S(s)), \bar{k}')$，$D$表示$\exists v < u \, (B(R_r(S(s)), v) \wedge S(v) = u \wedge B(\ell(S(s)), \overline{j + 1}))$。
5. $\mathrm{Fin}$是$B(\ell(t), \bar{h})$在卤停数$h$上的析取，加上$B(R_0(t), y)$。卤停数是卤停点$n + 1$以及非指令的跳转目标。
6. 返回 $\exists c \, \exists d \, \exists t \, \bigl(\mathrm{Init} \wedge \forall s < t \, \bigvee_j \mathrm{Step}_j(s) \wedge \mathrm{Fin}\bigr)$。
:::

`examples/F5/arith`中的函数`Formula`在 F2 的公式树上执行该算法，`Expand`把每个原子$B$替换成它自身的有界定义。对于加法程序，该公式含有$76$个原子$B$。@fig:ginc-formula显示了它们的位置。

::: figure fig:ginc-formula {fig=f5-ginc-formula width=1.0}
$\mathrm{Graph}_P$部分的加法程序，包含每部分的原子数量$B$。$\mathrm{Init}$包含$5$，$\mathrm{inc}$的每一步包含$10$，$\mathrm{dec}$的每一步包含$12$，$\mathrm{Fin}$包含$3$，所有情况均对应$76$。
:::

::: proposition prop:ginc-graph (图表是 $\Sigma_1$) {lean="none: the proof needs the beta function inside the language of arithmetic, and it is long"}
对于每一个寄存器程序$P$和每一个$k$，公式$\mathrm{Graph}_P$的@alg:ginc-sigma-one是$\Sigma_1$。它在$\mathfrak{N}$中于$n_1, \dots, n_k, m$处成立，当且仅当$P$在$(n_1, \dots, n_k)$上终止并输出$m$。映射$P \mapsto \mathrm{Graph}_P$是可计算的。
:::

::: proof
步骤2到4中的界限项中，约束变量不出现，因此$\exists c \, \exists d \, \exists t$之后的公式是受限的。假设$P$在经过$t$步后以输出$m$终止。由@thm:inc-beta可知，存在某些$c$和$d$编码了该运行过程。Init成立，每个$s < t$满足指令$\ell(s)$的一步操作，且Fin成立。反之，设$c$、$d$、$t$满足该公式，且令$c'_s$为从位置$bs, \dots, bs + m + 1$读取的配置。Init说明$c'_0$是初始状态。对于$s < t$，成立的析取项指明了一条非终止指令，并强制$c'_{s+1}$为下一个配置。由归纳法可知，$c'_s$是运行在$s$步后的配置。Fin说明该运行在$t$处终止，此时寄存器$0$中包含$m$。
:::

## 见证

一个为真的$\mathrm{Graph}_P$实例有一个见证，并且见证可以被检验。

::: algorithm alg:ginc-witness (构建并检验见证)
输入一个程序$P$和输入$n_1, \dots, n_k$。输出$c$、$d$、$t$和$m$，使其满足$\mathrm{Graph}_P$，或在$P$不终止时输出空内容。

1. 运行 $P$。若它在 $t$ 步后停止，并输出 $m$，则将该运行写成一个长度为 $b(t + 1)$ 的序列。
2. 求该数列的$c$和$d$，通过@alg:inc-beta。
3. 检查有界部分。一个原子$B(i, u)$是余项。量词$\exists u < S(c)$的首个合取项是$B(i, u)$，其候选为$u = \beta(c, d, i)$。量词$\forall s < t$遍历$t$个值。
:::

第三步是唯一的捷径。界限$S(c)$有上万位数字，而在@alg:pa-delta-zero中对其进行搜索将永远不会结束。由于$B(i, u)$对一个$u$成立，答案相同。这一列出`examples/F5/arith`的过程体现了步骤3和4的效果。

```go file=examples/F5/arith/sigma.go region=effect
if in.Op == regm.Inc {
    return fol.Conj(Beta(l, Num(j+1)),
        Ex("u", fol.F("S", fol.V("c")), fol.Conj(Beta(a, u), Beta(b, fol.F("S", u)))))
}
zero := conj([]*fol.Formula{fol.Equals(u, Num(0)), Beta(b, Num(0)), Beta(l, Num(in.K))})
down := Ex("v", u, conj([]*fol.Formula{Beta(b, v), fol.Equals(fol.F("S", v), u), Beta(l, Num(j+1))}))
return Ex("u", fol.F("S", fol.V("c")), fol.Conj(Beta(a, u), fol.Disj(zero, down)))
```

对于在$(2, 1)$上的加法程序，运行需要$11$步。见证人有$d = 59!$，而$c$有$4891$位数字。测试会检查加法、乘法和截断减法程序在小输入上的见证人，并验证错误输出会失败。

## 西格玛一集

::: theorem thm:ginc-ce-sigma-one (C.e. 集合是 $\Sigma_1$) {lean="none: the proof needs that the graphs of partial recursive functions are Sigma one, which this library has not stated yet"}
一个集合$A \subseteq \mathbb{N}^k$是可枚举的，当且仅当它是$\Sigma_1$。它可判定，当且仅当$A$及其补集都是$\Sigma_1$。
:::

::: proof
设$\exists y_1 \cdots \exists y_n \, \varphi$定义$A$。由@alg:pa-delta-zero可知，$\varphi$定义了一个可判定关系，而$A$是其投影。因此，由@prop:cenum-projection可知，$A$是可枚举的，通过配对函数（@alg:rgm-pair）实现。反之，设$A$为程序$P$（@def:cenum-ce）的函数域。则$A$由$\exists y \, \mathrm{Graph}_P(x_1, \dots, x_k, y)$定义，将$\exists y$移入块后变为$\Sigma_1$。第二个结论由@thm:cenum-complement得出，同样通过配对实现。
:::

特别地，停机集 $K$（@def:halt-halting-set）是 $\Sigma_1$。设 $U$为@alg:halt-universal的通用程序，并定义 $\kappa(x) = \exists y \, \mathrm{Graph}_U(x, x, y)$。则 $e \in K$当且仅当 $\mathfrak{N} \models \kappa(\bar{e})$。第十章进一步讨论量词：本节的集合属于这一层次的层级结构的第一级。

::: check chk:ginc-definable
1. 一个拥有寄存器$0$到$3$的程序，其$B$有多少个原子$\mathrm{Init}$？
2. 为何必须排除$\mathrm{Graph}_P$中的停机指令？
3. $K$的补集是$\Sigma_1$集吗？
:::

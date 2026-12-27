---
title: 顺序与Coxeter数
---

我们已经知道各经典类型群$W$的阶。现在对每个根系计算它，包括那些大型根系。

## 由子群链得到的群阶

对于$0 \leq k \leq \ell$，令$W_k$是由$s_1, \dots, s_k$生成的$W$的子群。于是$W_0 = \{e\}$，且$W_\ell = W$。由$\alpha_1, \dots, \alpha_k$张成的子空间$E_k$中的根，在$E_k$中构成一个根系，其基为：对$\Delta$而言，（B2）说明这些根的系数都是同号的整数。由@thm:wgrp-generated，它的韦伊群由$s_1, \dots, s_k$生成。所以$W_k$就是这个韦伊群，它在与$E_k$正交的向量上取恒等。

设$k \geq 1$，并设$v \in E_k$是满足$\langle v, \alpha_k\rangle = 1$且对$j < k$有$\langle v, \alpha_j\rangle = 0$的向量。它位于$W_k$的闭基本室中。由@prop:wgrp-stabilizer，它在$W_k$中的稳定子由$s_1, \dots, s_{k-1}$生成，所以它就是$W_{k-1}$。由轨道-稳定子定理（@thm:act-orbit-stabilizer）
$$ \lvert W_k\rvert = \lvert W_kv\rvert \cdot \lvert W_{k-1}\rvert . $$ {#eq:wgrp-chain}

::: algorithm alg:wgrp-order (韦伊群的阶)
输入：整数$a_{ij} = \langle\alpha_i, \alpha_j\rangle$。输出：$\lvert W\rvert$。

1. 对$k = \ell, \ell - 1, \dots, 1$，分别取满足$p_k = 1$和$p_j = 0$的点（$j \neq k$）。在$s_1, \dots, s_k$的作用下（@alg:wgrp-orbit），求它的轨道。
2. 返回$\ell$轨道大小的乘积。
:::

该算法的点对$j > k$也满足$p_j = 0$，因此它与$v$可能相差一个与$E_k$正交的向量。群$W_k$保持这一差值不变，所以轨道大小相同。

```go file=examples/A9/weyl/weyl.go region=chain
for k := len(a); k > 0; k-- {
    p := make([]int, len(a))
    p[k-1] = 1
    orbit, _ := Orbit(a, p, k)
    sizes = append(sizes, len(orbit))
}
```

::: example ex:wgrp-chain-d4 ($D_4$的链)
简单根是$\varepsilon_1 - \varepsilon_2$、$\varepsilon_2 - \varepsilon_3$、$\varepsilon_3 - \varepsilon_4$和$\varepsilon_3 + \varepsilon_4$。对于$k = 4$，该点是$v = \tfrac12(1, 1, 1, 1)$。它与前三个简单根正交，并且$\langle v, \alpha_4\rangle = 1$。$W(D_4)$的元素置换坐标，并改变偶数个符号。因此轨道由具有偶数个负号的向量$\tfrac12(\pm1, \pm1, \pm1, \pm1)$组成。这样的向量共有$1 + 6 + 1 = 8$个。

前三个简单反射交换相邻坐标，因此$W_3$、$W_2$和$W_1$分别是$S_4$、$S_3$和$S_2$。对于$k = 3$，我们可以取点$(0, 0, 0, -1)$，其轨道有$4$个点。对于$k = 2$和$k = 1$，轨道也有$3$和$2$个点，道理相同。所以$\lvert W(D_4)\rvert = 8 \cdot 4 \cdot 3 \cdot 2 = 192$。这与由@prop:wgrp-classical得到的$2^3 \cdot 4!$一致。
:::

## 例外类型

第九章构造了$F_4$、$E_6$、$E_7$和$E_8$。本节只需要它们的简单根，作为数据：

- $F_4$在$\mathbb{R}^4$：$\varepsilon_2 - \varepsilon_3$，$\varepsilon_3 - \varepsilon_4$，$\varepsilon_4$，$\tfrac12(\varepsilon_1 - \varepsilon_2 - \varepsilon_3 - \varepsilon_4)$；
- $E_8$在$\mathbb{R}^8$中：$\alpha_1 = \tfrac12(\varepsilon_1 - \varepsilon_2 - \varepsilon_3 - \dots - \varepsilon_7 + \varepsilon_8)$，$\alpha_2 = \varepsilon_1 + \varepsilon_2$，以及对$3 \leq i \leq 8$有$\alpha_i = \varepsilon_{i-1} - \varepsilon_{i-2}$；
- $E_7$和$E_6$：分别是$E_8$的前七个和前六个简单根。

这些向量的数$\langle\alpha_i, \alpha_j\rangle$都是整数。我们的程序不断应用简单反射，直到没有新的向量出现。它找到$48$、$72$、$126$和$240$个向量，且每个向量的系数都同号。

这足以说明，我们得到了以这些为基的根系。集合$\Phi$中的每个向量$w\alpha_i$都是$\Delta$的整数组合。@eq:wgrp-conjugate的计算只用到$w$保持内积这一点。所以关于$w\alpha_i$的反射是$ws_iw^{-1}$，它保持$\Phi$。这就得到（R1）和（R3）。数$\langle w\alpha_i, w'\alpha_j\rangle = \langle w'^{-1}w\alpha_i, \alpha_j\rangle$是整数，这就是（R4）。对于（R2），只需考虑一个简单根，因为$\Phi$中的每个元素都是$w\alpha_i$，并且可以应用$w^{-1}$。若$\alpha_i$和$c\alpha_i = w\alpha_j$都在$\Phi$中，则$c$是整数，$1/c$也是整数，因为$w^{-1}\alpha_i = \tfrac1c\alpha_j$。所以$c = \pm1$，从而（R2）成立。

现在@alg:wgrp-order给出各群的阶。对于$E_8$，八个轨道的大小是$240, 56, 27, 16, 10, 3, 2, 2$，其乘积为$696729600$。对于$F_4$，大小是$24, 8, 3, 2$，乘积为$1152$。表中汇总了各群的阶，以及正根的个数$N$，还有一个我们接下来定义的数$h_W$。

| 类型 | $N$ | $\lvert W\rvert$ | $h_W$ |
| --- | --- | --- | --- |
| $A_1$, $A_2$, $A_3$, $A_4$ | $1$, $3$, $6$, $10$ | $2$, $6$, $24$, $120$ | $2$, $3$, $4$, $5$ |
| $B_2$, $B_3$, $B_4$ | $4$, $9$, $16$ | $8$, $48$, $384$ | $4$, $6$, $8$ |
| $D_4$, $D_5$ | $12$, $20$ | $192$, $1920$ | $6$, $8$ |
| $G_2$ | $6$ | $12$ | $6$ |
| $F_4$ | $24$ | $1152$ | $12$ |
| $E_6$ | $36$ | $51840$ | $12$ |
| $E_7$ | $63$ | $2903040$ | $18$ |
| $E_8$ | $120$ | $696729600$ | $30$ |

## 所有简单反射的乘积

::: definition def:wgrp-coxeter-number (Coxeter 数)
设$\Phi$是不可约根系，基为$\alpha_1, \dots, \alpha_\ell$。根系$\Phi$的**Coxeter数**是元素$c = s_1s_2\cdots s_\ell$在$W$中的阶$h_W$。
:::

::: lean def:wgrp-coxeter-number
:::

在$A_2$中，元素$c = s_1s_2$是旋转$120^\circ$的旋转，所以$h_W = 3$（@fig:wgrp-coxeter-element-a2）。

::: figure fig:wgrp-coxeter-element-a2 {fig=a9-wgrp-coxeter-element-a2 width=0.55}
$c = s_1s_2$是$W(A_2)$的元素。$\alpha_2$的镜像将$v$映射到$s_2v$（以灰色表示），而$\alpha_1$的镜像将$s_2v$映射到$cv$。这是一次旋转，角度为$120^\circ$。经过三次这样的旋转，依次通过$cv$和$c^2v$，最终回到$v$。
:::

$h_W$是否依赖于我们的选择？该定义用到一个基，以及基中元素的顺序。

- *基。* 由@thm:wgrp-regular，其他任何基都是$u\Delta$，其中$u \in W$。它的反射是$us_iu^{-1}$，若按同样方式给基编号，它们的乘积是$ucu^{-1}$。它与$c$的阶相同。
- *简单反射的顺序。* 把第一个因子移到末尾，得到$s_2\cdots s_\ell s_1 = s_1cs_1$，它是$c$的共轭。按相反的顺序则得到$c^{-1}$。所以这些改变不影响结果。对于其余所有顺序，我们用下一个定理。

::: theorem thm:wgrp-coxeter-conjugate (所有简单反射的乘积（不证）) {lean="none: Mathlib has no Coxeter elements, and the book gives no proof"}
设$\Delta$为根系$\Phi$的一个基。任意两个使用所有简单反射$\Delta$的乘积（每个反射恰好使用一次，且顺序任意）在$W$中是共轭的。证明见[@humphreys1990，命题3.16]；另参见[@armstrong2009，引理2.6.2]。
:::

所以$h_W$只依赖于$\Phi$。我们的测试对每种秩不超过$8$的不可约类型，随机取二十个因子顺序计算阶，没有发现别的值。

::: proposition prop:wgrp-coxeter-table (Coxeter 数) {lean="none: a computation of the Coxeter numbers of all types; Mathlib does not construct the root systems of each type"}
以下类型的不可约根系具有这些Coxeter数。

| 类型 | $A_n$ | $B_n$、$C_n$ | $D_n$、$n \geq 3$ | $G_2$ | $F_4$ | $E_6$ | $E_7$ | $E_8$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $h_W$ | $n + 1$ | $2n$ | $2n - 2$ | $6$ | $12$ | $12$ | $18$ | $30$ |

在这些类型中，都有$2N = \ell h_W$。
:::

::: proof
我们使用@prop:rsys-classical的基。

*$A_n$。* 这里$c$是换位乘积$(1\ 2)(2\ 3)\cdots(n\ \ n{+}1)$，最后一个因子先作用。它对$i \leq n$把$i$映到$i + 1$，把$n + 1$映到$1$。所以它是$n + 1$个字母的一个轮换，阶为$n + 1$。

*$B_n$和$C_n$。* 最后一个因子改变最后一个坐标的符号。所以对$i < n$有$c\varepsilon_i = \varepsilon_{i+1}$，并且$c\varepsilon_n = -\varepsilon_1$。$c$的幂先依次把$\varepsilon_1$送到$\varepsilon_2, \dots, \varepsilon_n, -\varepsilon_1, \dots, -\varepsilon_n$，再送回$\varepsilon_1$。所以阶是$2n$。

*$D_n$.* 乘积 $s_{n-1}s_n$ 会改变最后两个坐标的符号。因此 $c\varepsilon_i = \varepsilon_{i+1}$ 对于 $i < n - 1$、$c\varepsilon_{n-1} = -\varepsilon_1$ 和 $c\varepsilon_n = -\varepsilon_n$ 成立。如前所述，$c$ 在前 $n - 1$ 个坐标上的阶是 $2(n - 1)$。这是偶数，所以 $c^{2n-2}\varepsilon_n = \varepsilon_n$，阶为 $2n - 2$。

*其他类型。* 在$G_2$中，$s_1s_2$的阶是$m_{12} = 6$。对于$F_4$、$E_6$、$E_7$和$E_8$，我们把程序中的$c$反复作用于简单根，直到它们全部回到原位。

*该方程。* 在经典类型中，根的个数分别为$2N$，$n(n + 1)$，$2n^2$和$2n(n - 1)$。对其他类型，根的个数分别为$12 = 2 \cdot 6$，$48 = 4 \cdot 12$，$72 = 6 \cdot 12$，$126 = 7 \cdot 18$和$240 = 8 \cdot 30$。
:::

第九章证明了这个类型列表是完备的。因此，该等式对每一个不可约根系都成立。此外，还有利用$c$的特征值进行证明的方法，无需依赖该列表。

::: theorem thm:wgrp-coxeter-roots (根与Coxeter数（不证明）) {lean="none: Mathlib has no Coxeter numbers, and the book gives no proof"}
设$\Phi$为一个秩为$\ell$且有$N$个正根的不可约根系。则$2N = \ell h_W$。斯坦因贝格给出了一个同时处理所有类型的证明[@steinberg1959]。从科克瑟关于$c$的特征值的定理推出的简明证明见于[@armstrong2009, 第2.7节]，其中科克瑟的定理未加证明地陈述。
:::

“不可约”这个词是必要的。在$A_1 \times A_2$中，元素$s_1s_2s_3$的阶是$6$，但$2N = 8$且$\ell = 3$。

由Chevalley关于在$W$下不变的多项式的定理，$W$的阶也是$E$上$\ell$个多项式的次数之积。对于$A_2$，次数为$2$和$3$。我们不使用这一结论。乘积公式见[@humphreys1990，第3.9节]。

::: check chk:wgrp-orders
1. 手动计算@alg:wgrp-order个轨道在$A_3$中的大小，并验证阶$24$。
2. 一个秩为$7$的根系是不可约的，其Coxeter数为$18$。它有多少个根？
3. 在$B_2$中计算$c = s_1s_2$及其所有幂。其中哪一个等于$w_0$？
:::

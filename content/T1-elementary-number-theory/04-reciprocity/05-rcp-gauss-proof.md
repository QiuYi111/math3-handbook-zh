---
title: 高斯和的证明
---

设$p$和$q$为不同的奇素数。高斯和$g$是$p^* = \left(\frac{-1}{p}\right) p$的一个平方根。用两种方式计算它的$q$次方。一方面，由欧拉准则得$g^q = g \cdot (p^*)^{(q-1)/2}$，且$(p^*)^{(q-1)/2} \equiv \left(\frac{p^*}{q}\right)$。另一方面，和的$q$次方在模$q$下等于各项$q$次方之和，这就把$g$变为$\left(\frac{q}{p}\right) g$。比较两式即可得到该定律。为使每一步都在整数范围内进行，我们用多项式$G(x)$代替复数$g$。

## 模 q 的幂

两个整系数多项式在模$q$下同余，是指它们的系数同余。乘积与和保持这种同余关系。

::: proposition prop:rcp-frobenius-sum (和的q次方)
设$q$为素数，$A(x)$为整系数多项式。则$A(x)^q \equiv A(x^q) \pmod q$。特别地，当$q$为奇数时，有$G(x)^q \equiv G(x^q) \pmod q$。
:::

::: proof
对于两个多项式，$(B + C)^q = \sum_{k} \binom{q}{k} B^k C^{q-k}$，当$0 < k < q$时$q \mid \binom{q}{k}$。所以$(B + C)^q \equiv B^q + C^q \pmod q$，由归纳法可知，和的$q$次方等于各项$q$次方之和。一项$c x^a$满足$(c x^a)^q = c^q x^{aq}$，由费马小定理得$c^q \equiv c$。所以$A(x)^q \equiv \sum c_a x^{aq} = A(x^q)$。
:::

## 模 q 的同余与分圆多项式

我们需要一个同时容许两条规则的同余关系：系数模$q$，以及模$\Phi_p(x) = 0$。当$A - B = qU + \Phi_p V$对整系数多项式$U$、$V$成立时，记作$A \equiv B \pmod{q, \Phi_p}$。这个关系也保持和与积。由于$\Phi_p$整除$x^p - 1$，模$x^p - 1$的同余也模$(q, \Phi_p)$成立，模$q$的同余也同样成立。

::: lemma lem:rcp-constant
设$c$为一个整数，且$c \equiv 0 \pmod{q, \Phi_p}$成立，则$q \mid c$。
:::

::: proof
记$c = qU + \Phi_p V$，并把所有系数对$q$取模。则$\bar c = \bar\Phi_p \bar V$是系数模$q$的多项式。若$\bar V \neq 0$，则它的首项系数乘以$\Phi_p$的首项系数1，在模$q$下不为$0$，所以右边的次数至少为$p - 1 \geq 2$。左边是常数。所以$\bar V = 0$，从而$\bar c = 0$，即$q \mid c$。
:::

## 第二个证明

::: proof (二次互反律的第二种证明)
设 $p^* = \left(\frac{-1}{p}\right) p$。以下所有同余都是模$(q, \Phi_p)$的意义下。由@thm:rcp-gauss-sum-square得$G(x)^2 \equiv p^*$。所以
$$
G(x)^q = G(x) \bigl(G(x)^2\bigr)^{(q-1)/2} \equiv (p^*)^{(q-1)/2} G(x).
$$
由@prop:rcp-frobenius-sum和@prop:rcp-shift，取$b = q$，得
$$
G(x)^q \equiv G(x^q) \equiv \left(\frac{q}{p}\right) G(x).
$$
所以 $\bigl((p^*)^{(q-1)/2} - \left(\frac{q}{p}\right)\bigr) G(x) \equiv 0$。乘以 $G(x)$，再用一次$G(x)^2 \equiv p^*$：
$$
\Bigl((p^*)^{(q-1)/2} - \left(\frac{q}{p}\right)\Bigr) p^* \equiv 0.
$$
左边是整数，所以由@lem:rcp-constant，$q$整除它。由于$q \nmid p^*$，我们得到$(p^*)^{(q-1)/2} \equiv \left(\frac{q}{p}\right) \pmod q$。由欧拉准则，左边$\equiv \left(\frac{p^*}{q}\right)$。两个数$\pm 1$若模$q \geq 3$同余，则相等，所以$\left(\frac{q}{p}\right) = \left(\frac{p^*}{q}\right)$。这是@sec:rcp-statement中定律的简写形式，其中$p$与$q$的角色互换。
:::

@fig:rcp-proof-map比较了两种证明。第一种证明是初等的，但掩盖了该定律的原因。第二种证明显示了该定律的来源：$\sqrt{p^*}$位于由$p$阶单位根生成的域中。取$q$次方在该域中有两种作用方式，而二者必须一致。这一思想可推广到三次及更高次的互反律，是代数数论的起点。

::: figure fig:rcp-proof-map {fig=t1-rcp-proof-map width=0.95}
二次互反律的两种证明。上图：高斯引理、艾森斯坦引理和矩形内格点的计数。下图：高斯和、它的平方$p^*$、$q$次方的两种算法，以及与欧拉准则的比较。
:::

::: check chk:rcp-gauss-proof
1. 对$A(x) = 1 + x$和$q = 3$检验@prop:rcp-frobenius-sum。
2. 在用到$p = 3$和$q = 5$的证明中，模5时$p^*$和$(p^*)^{(q-1)/2}$分别是多少？该证明给出哪个符号？
:::

---
title: 科斯坦特的分拆函数
---

弗罗伊登塔尔公式需要所有较高权的重数。科斯坦特公式直接给出一个重数，它是分拆函数$p$在@def:hwm-partition-function上的交错和。

## 公式

::: proposition prop:wchf-kostant (科斯坦特的重数公式) {lean="none: needs the Weyl character formula and the partition function; Mathlib does not have the formula"}
设$\lambda \in \Lambda^+$，$\mu \in \Lambda$。则
$$ m_\lambda(\mu) = \sum_{w \in W} \varepsilon(w)\, p\bigl(w(\lambda + \rho) - (\mu + \rho)\bigr) . $$ {#eq:wchf-kostant}
:::

::: proof
在@sec:wchf-character-formula的环$\mathcal{E}$中运算。由@thm:wchf-character-formula和@lem:wchf-verma-character，我们可以除以$D$，再由@eq:wchf-partition得到
$$ \operatorname{ch} L(\lambda) = D^{-1}A_{\lambda + \rho} = \sum_{w \in W}\sum_{\gamma \in Q^+} \varepsilon(w)p(\gamma)\, e^{w(\lambda + \rho) - \rho - \gamma} . $$
指数恰好是$\mu$当且仅当$\gamma = w(\lambda + \rho) - (\mu + \rho)$。若它不在$Q^+$中，则它在$p$下的值为$0$。因此，$e^\mu$的系数就是@eq:wchf-kostant的右边。
:::

$w = 1$对应的项是$p(\lambda - \mu)$，即$\mu$在$M(\lambda)$中的重数。其他项对它加以修正。从模的角度看，它们属于@eq:wchf-verma-sum中的其他韦尔马模。

## 情形 $A_2$

由@eq:hwm-partition-a2，对整数$a, b \geq 0$有$p(a\alpha_1 + b\alpha_2) = \min(a, b) + 1$。因此$p(\alpha_1 + \alpha_2) = 2$，$p(2\alpha_1 + 2\alpha_2) = 3$（@fig:wchf-kostant）。

::: figure fig:wchf-kostant {fig=a9-wchf-kostant width=0.95}
$p$计数的是$A_2$的正根之和。左边是$\alpha_1 + \alpha_2$的两种写法。右边是$2\alpha_1 + 2\alpha_2$的三种写法。每条路径都从$0$走到这个和。箭头的先后顺序无关，所以每组路径只按一种顺序画出。
:::

::: example ex:wchf-kostant-adjoint (伴随模的两个权)
设$\mathfrak{g} = \mathfrak{sl}_3$，$\lambda = (1, 1)$，因此$\lambda + \rho = 2\rho$，其中$\rho = \alpha_1 + \alpha_2$。六个点$w(2\rho)$是两倍根。

对于$\mu = 0$，我们需要$p(w(2\rho) - \rho)$。对于$w = 1$，它是$p(\rho) = 2$。接下来的点是$2\alpha_1 - \rho = \alpha_1 - \alpha_2$和$2\alpha_2 - \rho$，它们不在$Q^+$中。所以只有一项不为$0$，并且$m_\lambda(0) = 2$。

对于$\mu = -\rho$，我们需要$p(w(2\rho))$。对于$w = 1$，它是$p(2\alpha_1 + 2\alpha_2) = 3$。两个反射$s_1$和$s_2$给出$2\alpha_2$和$2\alpha_1$，其中$p = 1$，符号为$-$。其余三个点是负的。所以$m_\lambda(-\rho) = 3 - 1 - 1 = 1$，正如模在$W$下的对称性所要求的那样。
:::

这个例子展示了如何用好该公式。答案只取决于$\mu$的轨道；而对于支配的$\mu$，只有少数几项不为$0$。

## 分拆函数的递推式

取$\lambda = 0$满足@eq:wchf-kostant，其中$\mu = -\gamma$。模$L(0)$只有一个权$0$。因此对满足$\gamma \neq 0$的$\gamma \in Q^+$，
$$ p(\gamma) = -\sum_{w \neq 1} \varepsilon(w)\, p\bigl(\gamma - (\rho - w\rho)\bigr) . $$ {#eq:wchf-partition-recursion}
对于$A_2$，五个向量$\rho - w\rho$具有$w \neq 1$，分别为$\alpha_1$、$\alpha_2$、$2\alpha_1 + \alpha_2$、$\alpha_1 + 2\alpha_2$和$2\alpha_1 + 2\alpha_2$。式@eq:wchf-partition-recursion中五个项的符号为$+, +, -, -, +$。对于$\gamma = \alpha_1 + \alpha_2$，这得到$p(\gamma) = p(\alpha_2) + p(\alpha_1) = 2$。

科斯坦特公式的项数是$\lvert W\rvert$。对于$E_8$，这是$696729600$，所以弗罗伊登塔尔公式在那里更适用。科斯坦特公式的优点在于它是显式的。@exr:wchf-kostant-source用它求出$\mathfrak{sl}_3$的全部重数。

::: check chk:wchf-kostant
1. 写出$\mathfrak{sl}_2$的科斯坦特公式，并验证$m_\lambda(\mu)$是$1$或$0$。
2. 求$m_\lambda(0)$，其中$\mathfrak{sl}_3$，$\lambda = k\rho$，整数$k \geq 0$。
:::

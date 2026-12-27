---
title: 构造
---

## 自由群与关系

设$R$为一个环，$M$为右$R$-模，$N$为左$R$-模。如同 A2 中那样，我们在数对的正式和上施加平衡映射的规则。

设$F$是集合$M \times N$上的自由阿贝尔群，即自由$\mathbb{Z}$-模（@def:modh-free），其基元素为$[m, n]$。在$F$中，$[m + m', n]$与$[m, n] + [m', n]$是不同的元素。

设$K$为$F$中由下列所有元素生成的子群
$$ [m + m', n] - [m, n] - [m', n], \qquad [m, n + n'] - [m, n] - [m, n'], \qquad [mr, n] - [m, rn] $$ {#eq:tnsm-relations}
其中$m, m' \in M$、$n, n' \in N$和$r \in R$。这些就是@def:tnsm-balanced-map的三条规则，当作必须变为$0$的元素。

::: definition def:tnsm-tensor-product (模的张量积)
设$R$为一个环，$M$为右$R$-模，$N$为左$R$-模。模$M$与$N$在$R$上的**张量积**是阿贝尔群
$$ M \otimes_R N = F / K, $$
其中$F$是$M \times N$上的自由阿贝尔群，$K$是由元素@eq:tnsm-relations生成的子群。$[m, n]$的等价类记作$m \otimes n$，映射$\otimes : M \times N \to M \otimes_R N$，$(m, n) \mapsto m \otimes n$，是张量映射。
:::

::: lean def:tnsm-tensor-product
:::

我们常写 $M \otimes N$。元素 $m \otimes n$是纯张量，如 A2（@def:tp-pure-tensor）所示，它们生成 $M \otimes_R N$。在 $M \otimes_R N$中，
$$ (m + m') \otimes n = m \otimes n + m' \otimes n, \qquad m \otimes (n + n') = m \otimes n + m \otimes n', \qquad mr \otimes n = m \otimes rn . $$
张量映射是平衡的，并且如@def:tnsm-balanced-map、$0 \otimes n = m \otimes 0 = 0$和$(km) \otimes n = k(m \otimes n) = m \otimes (kn)$所示，对每个整数$k$成立。由于$-(m \otimes n) = (-m) \otimes n$，每个元素都是有限和$\sum_i m_i \otimes n_i$。

::: example ex:tnsm-z2-z2 (这个群$\mathbb{Z}/2 \otimes_{\mathbb{Z}} \mathbb{Z}/2$)
这里$F \cong \mathbb{Z}^4$的基是$[a, b]$，其中$a, b \in \{0, 1\}$，而在$\mathbb{Z}$上，第三类关系由前两类推出（见@ex:tnsm-balanced的例3）。关系$[0 + 0, b] - [0, b] - [0, b] = -[0, b]$把$[0, b]$放入$K$，同样地$[1, 0] \in K$。然后$[1 + 1, 1] - [1, 1] - [1, 1] = [0, 1] - 2[1, 1]$把$2[1, 1]$放入$K$。这四个元素张成子群$L \subseteq K$，其指数为$2$。模$L$时，每个$[a, b]$都是$ab\,[1, 1]$，所以第一类或第二类关系都是$[1, 1]$的偶数倍，因为$(a + a') \bmod 2 - a - a'$和$(b + b') \bmod 2 - b - b'$是偶数。因此$K = L$且$\mathbb{Z}/2 \otimes \mathbb{Z}/2 = \{0, 1 \otimes 1\} \cong \mathbb{Z}/2$（@fig:tnsm-construction）。
:::

::: figure fig:tnsm-construction {fig=a6-tnsm-construction width=0.95}
$\mathbb{Z}/2 \otimes \mathbb{Z}/2$的构造。左图：自由群$F = \mathbb{Z}^4$的四个基元素$[a, b]$；其中三个空心元素属于$K$。中图：三个关系把$[0, b]$、$[a, 0]$和$2[1, 1]$放入$K$。右图：商群$F/K$有两个元素$0$和$1 \otimes 1$。
:::

纯张量可以是$0$，而两个因子都非零：在$\mathbb{Z}/2 \otimes \mathbb{Z}/3$中，$1 \otimes 1 = 3 \otimes 1 = 1 \otimes 3 = 1 \otimes 0 = 0$。要证明一个张量不是$0$，需要下一个定理。

## 泛性质

::: theorem thm:tnsm-universal (张量积的泛性质)
设$R$为一个环，$M$为一个右$R$-模，$N$为一个左$R$-模。

1. 对每个阿贝尔群$A$和每个平衡映射$\beta : M \times N \to A$，恰有一个群同态$\tilde\beta : M \otimes_R N \to A$满足
$$ \tilde\beta(m \otimes n) = \beta(m, n) \qquad \text{for all } m \in M, \ n \in N . $$ {#eq:tnsm-universal}
2. 设$T$是一个阿贝尔群，带有满足第1条性质的平衡映射$\tau : M \times N \to T$。则满足$\varphi(m \otimes n) = \tau(m, n)$的同态$\varphi : M \otimes_R N \to T$是同构。
:::

::: proof
1. 存在性。由于$F$是自由的，存在同态$\Phi : F \to A$，使$\Phi([m, n]) = \beta(m, n)$成立（@thm:modh-free-universal）。@def:tnsm-balanced-map的规则1至3说明$\Phi$在$K$上为零，因此$\Phi$诱导出$\tilde\beta$，满足@eq:tnsm-universal（@thm:modh-isomorphism-theorems，在$\mathbb{Z}$上）。唯一性。纯张量生成$M \otimes_R N$，而@eq:tnsm-universal在纯张量上确定了$\tilde\beta$。

2. 第1条给出$\varphi$，而$T$的性质给出满足$\psi(\tau(m, n)) = m \otimes n$的$\psi : T \to M \otimes_R N$。然后$\psi\varphi$固定每个$m \otimes n$，所以由第1条的唯一性得$\psi\varphi = \mathrm{id}$。同样可得$\varphi\psi = \mathrm{id}$。
:::

::: lean thm:tnsm-universal
:::

第2项的证明与@thm:tp-universal相同。例如，从$\mathbb{Z}/2 \times \mathbb{Z}/2$到$\mathbb{Z}/2$的平衡映射$(a, b) \mapsto ab$将$(1, 1)$映射为$1$，因此得到$1 \otimes 1 \neq 0$，正如@ex:tnsm-z2-z2所发现的那样。

## 在交换环上

当$R$可交换时，每个$R$-模也是右模，其作用为$mr = rm$。

::: proposition prop:tnsm-commutative (在交换环上的张量积)
设$R$是一个交换环，设$M$和$N$是$R$-模。

1. $M \otimes_R N$是一个$R$-模，具有$r(m \otimes n) = (rm) \otimes n = m \otimes (rn)$。
2. 张量映射是$R$-双线性的。对于每个$R$-模$P$和每个双线性映射$\beta : M \times N \to P$，@thm:tnsm-universal的同态$\tilde\beta$是$R$-线性的。
:::

::: proof
1. 固定 $r \in R$，并令 $\beta_r(m, n) = (rm) \otimes n$。它在每个变量上是可加的，且对于 $s \in R$，
$$ \beta_r(ms, n) = (rs)m \otimes n = (sr)m \otimes n = (rm)s \otimes n = (rm) \otimes sn = \beta_r(m, sn), $$
使用$rs = sr$。因此@thm:tnsm-universal给出$\lambda_r$，其中取$\lambda_r(m \otimes n) = (rm) \otimes n$，我们再令$rx = \lambda_r(x)$。模规则对纯张量成立，且两边对$x$都可加，所以对所有$x$都成立。最后$(rm) \otimes n = mr \otimes n = m \otimes rn$。
2. 由第1项，张量映射是双线性的。如果$\beta$是双线性的，则$\tilde\beta(r(m \otimes n)) = \beta(rm, n) = r\tilde\beta(m \otimes n)$，且$\tilde\beta(rx) = r\tilde\beta(x)$两边对$x$都可加。
:::

::: lean prop:tnsm-commutative
:::

在域上，$M \otimes_R N$是A2（@def:tp-tensor-product）的张量积。

## 双模给出模

从左边对$M$进行额外作用，或从右边对$N$进行额外作用，使$M \otimes_R N$成为模。

::: proposition prop:tnsm-bimodule (双模给出模)
设$R$、$S$和$T$是环，设$M$是$(S, R)$-双模（@def:lmod-bimodule），并设$N$是左$R$-模。

1. $M \otimes_R N$是左$S$-模，且$s(m \otimes n) = (sm) \otimes n$。
2. 如果$N$是$(R, T)$-双模，那么$M \otimes_R N$是右$T$-模，且$(m \otimes n)t = m \otimes (nt)$，再结合第1项，它还是$(S, T)$-双模。
:::

::: proof
1. 固定$s \in S$，令$\beta_s(m, n) = (sm) \otimes n$。它对每个变量都可加，而双模律$(sm)r = s(mr)$给出
$$ \beta_s(mr, n) = (s(mr)) \otimes n = ((sm)r) \otimes n = (sm) \otimes rn = \beta_s(m, rn). $$
所以，由@thm:tnsm-universal得到$\lambda_s$，且$\lambda_s(m \otimes n) = (sm) \otimes n$，模规则如同@prop:tnsm-commutative的证明中那样推出。
2. 同样地，$(m, n) \mapsto m \otimes (nt)$是平衡的，并给出$T$的右作用。在纯张量上，$(s(m \otimes n))t = (sm) \otimes (nt) = s((m \otimes n)t)$，所以处处有$(sx)t = s(xt)$。
:::

::: lean prop:tnsm-bimodule
:::

每个环$R$通过两侧的乘法成为$(R, R)$-双模。

::: proposition prop:tnsm-unit (与环作张量积)
设$R$是环，$N$是左$R$-模。映射$r \otimes n \mapsto rn$是左$R$-模的同构$R \otimes_R N \cong N$，其逆映射为$n \mapsto 1 \otimes n$。同样地，对右$R$-模$M$有$M \otimes_R R \cong M$。
:::

::: proof
平衡映射$(r, n) \mapsto rn$（@ex:tnsm-balanced的情况1）给出$\varphi$，且$\varphi(r \otimes n) = rn$。它是$R$-线性的（@prop:tnsm-bimodule），因为$\varphi(s(r \otimes n)) = (sr)n = s\varphi(r \otimes n)$。又由$\psi(n) = 1 \otimes n$，$\varphi\psi(n) = n$与$\psi\varphi(r \otimes n) = 1 \otimes rn = r \otimes n$成立。所以$\psi\varphi$在纯张量上是恒等映射，从而处处是恒等映射。情况$M \otimes_R R$同理。
:::

::: lean prop:tnsm-unit
:::

::: check chk:tnsm-construction
1. 在关于$\mathbb{Z}/2 \otimes \mathbb{Z}/2$的自由群$F$中，将$[1, 0]$写成$K$的生成元的整数线性组合。
2. 由关系式@eq:tnsm-relations证明$(-m) \otimes (-n) = m \otimes n$。
3. 证明$\mathbb{Z}/3 \otimes \mathbb{Z}/5$中的每一个纯张量都是$0$。
4. 在@prop:tnsm-unit的同构$\mathbb{Z} \otimes_{\mathbb{Z}} \mathbb{Z}/6 \cong \mathbb{Z}/6$下，求$4 \otimes 5$的像。
:::

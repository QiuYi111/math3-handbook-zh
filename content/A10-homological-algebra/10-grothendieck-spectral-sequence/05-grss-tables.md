---
title: 表格
---

## 互素阶

::: proposition prop:grss-coprime (互素阶) {lean="none: the statement uses the Lyndon Hochschild Serre spectral sequence, which Mathlib does not have"}
设$N$和$Q = G/N$是阶互素的有限群。对每个$G$-模$A$和每个$n \geq 1$，存在分裂正合列
$$ 0 \to H^n(Q, A^N) \xrightarrow{\ \operatorname{inf}\ } H^n(G, A) \xrightarrow{\ \operatorname{res}\ } H^n(N, A)^Q \to 0 . $$ {#eq:grss-coprime}
:::

@exr:grss-coprime要求证明：页面内部是$0$，且从左边到下边的微分都不能非零。对于$G = S_3$和$A = \mathbb{Z}$，这证明了@ex:grss-opening中表格的最后一行是$H^n(S_3, \mathbb{Z})$。@fig:grss-s3给出了该页。

::: figure fig:grss-s3 {fig=a10-grss-s3 width=0.95}
$C_3$在$S_3$中的第二页，其中$A = \mathbb{Z}$。这些点是$0$。对角线$p + q = n$上的群给出$H^n(S_3, \mathbb{Z})$。灰色对角线的总次数为$4$，阶为$6$。
:::

::: example ex:grss-dihedral (二面体群)
设$\ell$为奇素数，设$D_\ell$是正$\ell$边形对称构成的群，其阶为$2\ell$。它的旋转构成$N = C_\ell$，反射通过$s \mapsto s^{-1}$作用于$N$。至于$S_3 = D_3$，反射通过$(-1)^k$作用于$H^{2k}(C_\ell, \mathbb{Z}) = \mathbb{Z}/\ell$。因此当$n \geq 1$时
$$ H^n(D_\ell, \mathbb{Z}) \cong \begin{cases} \mathbb{Z}/2\ell & \text{if } n \equiv 0 \pmod 4 , \\ \mathbb{Z}/2 & \text{if } n \equiv 2 \pmod 4 , \\ 0 & \text{if } n \text{ is odd} . \end{cases} $$ {#eq:grss-dihedral}
计算机可以为互素阶的循环正规子群和循环商群生成这样的表格。函数`Page`在`examples/A10/grss/lhs.go`中对商群的每个作用做这件事，其测试将结果与标准复形比较。
:::

## 扩张的第一个微分

如果阶不互素，微分就很重要。设$N$为阿贝尔群。则$Q$通过$xn = gng^{-1}$作用于$N$，其中$g \in G$在$x$之上，且$G$是$N$被$Q$扩张。由@thm:grco-extensions可知，它有一个类$c \in H^2(Q, N)$。$Q$-模的同态$\varphi\colon N \to A$给出一个类$\varphi_\ast c \in H^2(Q, A)$。

::: proposition prop:grss-transgression (扩张的横截) {lean="none: the statement uses the Lyndon Hochschild Serre spectral sequence, which Mathlib does not have"}
设$N$为阿贝尔群，设$A$是$Q$-模。横截$d_2\colon H^1(N, A)^Q \to H^2(Q, A)$是映射
$$ \operatorname{Hom}_Q(N, A) \to H^2(Q, A) , \qquad \varphi \mapsto -\varphi_\ast c . $$ {#eq:grss-transgression}
:::

@exr:grss-transgression引向证明。满足$\varphi_\ast c \neq 0$的同态$\varphi$不能存活。这意味着$\varphi$不是$G$上交叉同态的限制（@fig:grss-transgression）。

::: figure fig:grss-transgression {fig=a10-grss-transgression width=0.95}
阶为$4$的群中$C_2$的横截，其中$A = \mathbb{F}_2$。每个位置都是$\mathbb{F}_2$。左图：对于$C_4$，类$c$不是$0$，且每个箭头都是同构$d_2$。填满的位置存活。右图：对于$C_2 \times C_2$，所有微分都是$0$。
:::

::: example ex:grss-order-four (两个四阶群)
设$N = C_2$是$G$的子群，满足$Q = C_2$和$A = \mathbb{F}_2$。在这两种情形下，所有$E_2^{p,q}$都是$\mathbb{F}_2$。存在唯一一个同态$\varphi \neq 0$，且$H^2(Q, \mathbb{F}_2) = \mathbb{F}_2$。

*群$C_4$。* 它不在$N$上分裂，所以$c \neq 0$和$d_2\varphi = -\varphi_\ast c \neq 0$。因此位置$(0, 1)$和位置$(2, 0)$在第$3$页上都是$0$。该谱序列具有乘积，在第$2$页上，这些乘积就是带符号的上积@hochschildserre1953。我们直接使用这一点，不作证明。这里$E_2 = \mathbb{F}_2[x] \otimes \mathbb{F}_2[t]$，其中$x$位于$(1, 0)$，$t = \varphi$位于$(0, 1)$，且$d_2t = x^2$。由@eq:spsq-leibniz可知，一个值决定了其余所有值：$d_2(x^pt^q) = q\,x^{p+2}t^{q-1}$。因此，当$q$为奇数时，$d_2\colon E_2^{p,q} \to E_2^{p+2,q-1}$是同构；当$q$为偶数时，它是$0$。只有满足$q$为偶数的位置$(0, q)$和位置$(1, q)$保留下来。每个总次数中恰有一个位置，这与$H^n(C_4, \mathbb{F}_2) \cong \mathbb{F}_2$一致。

*兰兰群 $C_2 \times C_2$.* 现在 $c = 0$。由 Künneth 定理 $\dim H^n(G, \mathbb{F}_2) = n + 1$。这是具有 $p + q = n$ 的点的数量，因此所有微分都是 $0$。
:::

## 从极限回到那一页

我们也可以利用一个已知的极限来研究$Q$。

::: example ex:grss-periodic (无限循环群)
设$G = \mathbb{Z}$，$N = m\mathbb{Z}$，$Q = C_m$，且$m \geq 2$；又设$A$是$C_m$-模。群$G$和$N$都是自由的，因此从次数$2$起，它们的上同调为$0$。由@thm:grco-free和@prop:grss-action-rows，$H^0(N, A) = A$和$H^1(N, A) = \operatorname{Hom}(m\mathbb{Z}, A) \cong A$都等于模$A$，因为$N$是中心元。因此这一页有两行相同的行$H^p(C_m, A)$。@prop:spsq-two-rows的长正合序列是
$$ \cdots \to H^{n}(\mathbb{Z}, A) \to H^{n-1}(C_m, A) \xrightarrow{\ d_2\ } H^{n+1}(C_m, A) \to H^{n+1}(\mathbb{Z}, A) \to \cdots . $$
当$n \geq 2$时，外侧群为$0$，且$d_2$是同构；当$n = 1$时，它是满射。因此，$C_m$的上同调在正次数上具有周期$2$，而我们无需使用周期解析就得到了这一点。
:::

::: check chk:grss-tables
1. 设$G = D_\ell$如@ex:grss-dihedral所示。求$H^n(D_\ell, \mathbb{F}_\ell)$在$n \leq 4$中的值。（反射作用于$H^q(C_\ell, \mathbb{F}_\ell) \cong \mathbb{F}_\ell$时，在$q = 1, 2$处表现为$-1$，在$q = 3, 4$处表现为$1$。）
2. 如果$G$是$N$与$Q$的半直积，为什么$d_2\varphi = 0$在@prop:grss-transgression中？
3. 利用@ex:grss-periodic，取$A = \mathbb{Z}$，由$H^1(C_m, \mathbb{Z}) = 0$和$H^2(C_m, \mathbb{Z})$求$H^n(C_m, \mathbb{Z})$。
:::

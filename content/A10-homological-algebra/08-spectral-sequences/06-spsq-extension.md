---
title: 扩张问题
---

## 一页，两组

极限页给出了$H^n$的各层。它不说明这些层如何拼在一起。从各层求出$H^n$，这就是**扩张问题**。

::: example ex:spsq-extension (一页，两组)
设$A$是阿贝尔群，$F^1A$是它的子群。设$C$是复形，它在次数$1$处为$A$，在其他次数处为$0$。令$F^0C = C$，设$F^1C$是复形，它在次数$1$处为$F^1A$，在另一个次数处为$F^2C = 0$。则$E_1^{0,1} = A/F^1A$且$E_1^{1,0} = F^1A$，所有微分都是$0$。极限是$H^1 = A$。

对于$A = \mathbb{Z}/4$且$F^1A = \{0, 2\}$，以及$A = \mathbb{Z}/2 \oplus \mathbb{Z}/2$且$F^1A = 0 \oplus \mathbb{Z}/2$，各页都相同。它们都在$(0, 1)$和$(1, 0)$处为$\mathbb{Z}/2$，微分都为$0$。但极限不同，如@fig:spsq-extension所示。
:::

::: figure fig:spsq-extension {fig=a10-spsq-extension width=0.95}
同一个极限页，两个群。在两个群中，实心点构成子群$F^1$。彩色箭头表明，要加多少次$F^1$之外的元素才能得到$0$：在$\mathbb{Z}/4$中加四次，在$\mathbb{Z}/2 \oplus \mathbb{Z}/2$中加两次。
:::

有时，各层就够了。

::: proposition prop:spsq-no-extension (各层何时足够) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
设$E_2^{p,q} \Rightarrow H^{p+q}$是环$R$上模的谱序列，固定$n$。

1. 若某一层$E_\infty^{p,n-p}$非零，其余各层均为$0$，则$H^n$与它同构。
2. 如果层是有限的，那么$\lvert H^n \rvert$是它们阶的乘积。
3. 若所有层都是投射模，或它们是有限的且两两阶数互素，则$H^n$同构于它们的直和。
:::

::: proof
第一部分的滤过只有一步，从$0$到$H^n$。第二部分是$\lvert F^pH^n \rvert = \lvert F^{p+1}H^n \rvert \cdot \lvert E_\infty^{p,n-p} \rvert$，用于每一步。第三部分看$0 \to F^{p+1}H^n \to F^pH^n \to E_\infty^{p,n-p} \to 0$。若商是投射的，序列分裂。现设子群阶$u$与商的阶$v$互素，且$1 = au + bv$。在$F^pH^n$上用$bv$相乘是$R$-线性的。它映入$F^{p+1}H^n$，因为$v$把商消灭。它在$F^{p+1}H^n$上是恒等映射，因为$bv = 1 - au$。因此序列分裂。对$p$从大到小归纳，$F^pH^n$是其各层的直和。
:::

所以，在域上，极限页的维数决定了$H^n$，直至同构。这样，更多的结构可以确定一个情形。如果@ex:spsq-extension中的群是$\mathbb{Z}/2$上的模，那么$\mathbb{Z}/4$就不可能。

## 乘积

许多极限是环，例如群的上同调连同杯积。若分次环$H$满足$F^pH^m \cdot F^{p'}H^n \subseteq F^{p+p'}H^{m+n}$，则它有*乘法滤过*。于是$H$的乘积诱导出各层上的乘积。

::: definition def:spsq-multiplicative (带有乘积的谱序列) {lean="none: Mathlib has no spectral sequences with products"}
一个**乘法谱序列**是模的谱序列，其定义在交换环上，并带有结合的双线性乘积。
$$ E_r^{p,q} \times E_r^{p',q'} \to E_r^{p+p',\,q+q'} $$
且对每一页都有
$$ d_r(xy) = d_r(x)\,y + (-1)^{p+q}\,x\,d_r(y) \quad \text{for } x \in E_r^{p,q} , $$ {#eq:spsq-leibniz}
且$E_{r+1}$上的乘积由$E_r$上的乘积诱导。如果同构@eq:spsq-convergence保持各层的乘积，则它*收敛*到带乘法滤过的分次环$H$。
:::

由@eq:spsq-leibniz，两个上循环的乘积是上循环，上循环与上边界的乘积是上边界。因此$E_{r+1}$继承了乘积。对环$E_r$的一组生成元，这一规则确定了$E_r$上所有的$d_r$。

::: example ex:spsq-leibniz (一个值与所有微分)
设$K$是一个特征为$0$的域。一个第一象限的乘法谱序列有
$$ E_2 = K[u] \otimes_K (K \oplus Kz) , \qquad z^2 = 0 , \quad uz = zu , $$
其中$u$位于位置$(0, 2)$，$z$位于位置$(3, 0)$。其极限在次数$0$上为$K$。这一页在$(0, 2m)$处有基$u^m$，在$(3, 2m)$处有基$u^mz$。只有两列非零，它们相距$3$。所以只有$d_3$可以非零，且对某个$c \in K$有$d_3u = cz$。

位置$(3, 0)$必须变为$0$，所以$c \neq 0$。把$z$换成$cz$，得到$d_3u = z$。$u$的总次数是偶数，所以由@eq:spsq-leibniz和归纳法得到
$$ d_3(u^m) = m\,u^{m-1}z , \qquad d_3(u^mz) = m\,u^{m-1}z^2 = 0 . $$ {#eq:spsq-power-rule}
在特征$0$下，对所有$m \geq 1$，这是从$Ku^m$到$Ku^{m-1}z$的同构。所以$E_4 = K$在$(0, 0)$处成立，与极限一致。微分的一个值决定了所有其他值。

在特征$\ell > 0$下，同一页若满足$d_3u = z$，则有$d_3(u^\ell) = 0$，且对$m \geq 1$的所有$u^{\ell m}$和$u^{\ell m - 1}z$，其类都保留下来。所以它的极限更大。
:::

规则@eq:spsq-power-rule是幂的求导法则，如同第一章的第一个复形。这一页是一个滤过复形。取环$K[u] \oplus K[u]z$，其中$du = z$，并令$F^p$由列$p$及更高列的元素组成。

极限页的乘积并非极限的完整乘积。如果一个位于$H$中的乘积$xy$处于比预期更小的滤过步中，那么它在层中的像为$0$。

::: example ex:spsq-two-rings (一页两环)
令$H = K[t]/(t^4)$，其中$t$的次数为$2$。令$F^0H = H$、$F^1H = F^2H = (t^2)$和$F^3H = 0$。由于$t^4 = 0$，这个滤过是乘法的。各层在位置$(0, 0)$、$(0, 2)$、$(2, 2)$、$(2, 4)$处有基$1$、$t$、$t^2$、$t^3$。$t$的类的平方位于$(0, 4)$处的层中，它等于$0$。

令$H' = K[x, y]/(x^2, y^2)$，其中$x$位于度$2$，$y$位于度$4$。设$F^1H' = F^2H' = (y)$和$F^3H' = 0$。两各层的基在各同位置为$1$、$x$、$y$、$xy$。在两种情形下，极限页都是环$K[x, y]/(x^2, y^2)$。但$H'$中每个度为$2$的元素的平方都是$0$，而在$H$中有$t^2 \neq 0$。
:::

所以，极限页上的关系$x^2 = 0$只说明$x^2$落在滤过的后面一步中。必须另想办法找出该页隐藏的乘积。

::: check chk:spsq-extension
1. 在极限页上，$H^2$的对角线在$(0, 2)$处为$\mathbb{Z}/2$，在$(1, 1)$处为$\mathbb{Z}/3$，在$(2, 0)$处为$\mathbb{Z}$。哪些群$H^2$是可能的？
2. 同样，在$(0, 2)$处为$\mathbb{Z}$，在$(2, 0)$处为$\mathbb{Z}/2$，在$(1, 1)$处为$0$。
3. 在乘法谱序列中，设$x$具有奇数的总次数。若$x$与$d_rx$可交换，则求$d_r(x^2)$。
:::

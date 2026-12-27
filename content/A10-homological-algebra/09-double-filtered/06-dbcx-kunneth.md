---
title: Künneth谱序列
---

## 张量积后的同调

设$C$是平坦右$R$-模构成的复形，$N$是左$R$-模。群$H_n(C)$不能决定$H_n(C \otimes_R N)$，但能决定第二页。

::: theorem thm:dbcx-kunneth (Künneth谱序列) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
设$C$是平坦右$R$-模构成的复形，且对所有$q < q_0$有$C_q = 0$。再设$N$是左$R$-模。存在一个谱序列
$$ E^2_{p,q} = \operatorname{Tor}_p^R(H_q(C), N) \Rightarrow H_{p+q}(C \otimes_R N) , $$ {#eq:dbcx-kunneth}
这就是**Künneth谱序列**。
:::

::: proof
设$Q \to N$是一个投射分解，设$D_{p,q} = C_q \otimes_R Q_p$，其中$d_Q$在水平方向，$d_C$在垂直方向。位置$(p, q)$对$p < 0$和对$q < q_0$都是$0$，因此所有对角线都是有限的。函子$- \otimes_R Q_p$是正合的，所以第$p$列的同调是$H_q(C) \otimes_R Q_p$。这给出了第一个序列中的$E^2_{p,q} = \operatorname{Tor}_p^R(H_q(C), N)$。

第$q$行是$C_q \otimes_R Q$。由于$C_q$是平坦的，它的同调在$p = 0$处是$C_q \otimes_R N$，在其余位置是$0$。因此第二个序列只有一行，其极限是$H_n(C \otimes_R N)$。
:::

如果所有$H_q(C)$都是平坦的，那么就只剩第$p = 0$列，而且$H_n(C \otimes_R N) \cong H_n(C) \otimes_R N$。

*两列。*设$N$有长度为$1$的投射分解。当$R$是主理想整环时，这对所有$N$都成立。于是当$p \geq 2$时$Q_p = 0$。所有对角线都是有限的，即使$C$没有上界也如此。这一页有第$p = 0$列和第$p = 1$列，而$d^2$向左移动两列，因此$E^2 = E^\infty$。和@prop:spsq-two-columns中一样，存在正合序列
$$ 0 \to H_n(C) \otimes_R N \to H_n(C \otimes_R N) \to \operatorname{Tor}_1^R(H_{n-1}(C), N) \to 0 . $$ {#eq:dbcx-two-columns}
当复形$D = N$只在次数$0$有非零项时，这就是@thm:exto-kunneth，图@fig:dbcx-kunneth展示的就是这种情况。

::: figure fig:dbcx-kunneth {fig=a10-dbcx-kunneth width=0.8}
在主理想整环上的克尤内特谱序列。有两个列，因此没有空间容纳微分。每条对角线有两个位置，它们是$H_n(C \otimes_R N)$的精确序列的两个端点。
:::

::: example ex:dbcx-kunneth-z4 (无穷多个位置与一个很小的极限)
设$R = \mathbb{Z}/4$，设$C$在次数$1$和$0$处为$R \xrightarrow{2} R$，再设$N = \mathbb{Z}/2$。则$H_0(C) = R/2R$和$H_1(C) = 2R$都与$\mathbb{Z}/2$同构。由@ex:exto-tor-z4可知，该页对所有$q = 0, 1$及所有$p \geq 0$都满足$E^2_{p,q} = \mathbb{Z}/2$。

复形$C \otimes_R N$是$\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2$。所以$H_0$和$H_1$的阶都是$2$，其余所有的$H_n$都是$0$。唯一可能的微分是$d^2\colon E^2_{p,0} \to E^2_{p-2,1}$。位置$(p, 1)$的总次数是$p + 1$。当$p \geq 1$时，那里不能剩下任何东西，所以$d^2$在$p \geq 3$上是同构。在总次数$1$处，我们有位置$(1, 0)$和$(0, 1)$，其中第一个保留下来，因为没有微分碰到它。因此$(0, 1)$消失，并且$d^2$在$p = 2$上也是同构。
:::

对$C$的上界限制是必要的。@eq:chcx-periodic的复形在每一维都是$\mathbb{Z}/4$，且$d = 2$，这是一个由自由模组成的正合复形。因此所有$E^2_{p,q}$都是$0$。但和$\mathbb{Z}/2$作张量积之后，微分都变为$0$，而每一维的同调都是$\mathbb{Z}/2$。

::: check chk:dbcx-kunneth
1. 设$C$是右模$M$的投射分解。那么@eq:dbcx-kunneth说明了什么？
2. 在@ex:dbcx-kunneth-z4中把$N$换成$\mathbb{Z}/4$。这一页是什么？
3. 为什么一个对$q < q_0$满足$0$的平坦模正合复形，在作$- \otimes_R N$之后仍是正合的？
:::

---
title: 答案与解法
---

## 自我检查

::: answer chk:spsq-opening
1. 第 1 轮去掉$x_1$和$y_1$，第 2 轮去掉$x_0'$和$y_1'$。现在$d(x_0 - x_1) = 0$，所以第 3 轮什么也不去掉。各页的大小依次为$8 \to 6 \to 4 \to 4$。$H^0$的基是$x_0 - x_1$、$x_2$，$H^1$的基类是$y_0$和$y_2$。
2. 二。第 1 轮取子复形和商复形的上同调。第 2 轮是从商复形的上同调到子复形的上同调的联系同态。
3. $x_0$和$x_0'$在$(0, 0)$，$y_0$在$(0, 1)$，$y_1'$在$(1, 0)$，$x_2$在$(2, -2)$，$y_2$在$(2, -1)$。
:::

::: answer chk:spsq-pages
1. $d_2$来自$(2, 1)$，$d_3$来自$(1, 2)$，$d_4$来自$(0, 3)$。
2. 只有$d_2\colon E_2^{0,1} \to E_2^{2,0}$可以非零。如果它等于$0$，那么$E_\infty = E_2$。否则它是同构，且$E_\infty = 0$。
3. $\dim E_{r+1}^{p,q} \leq \dim \ker d_r \leq \dim E_r^{p,q}$. 相等表示 $\ker d_r = E_r^{p,q}$.
:::

::: answer chk:spsq-couples
1. 若$E = 0$，则$\ker i = \operatorname{im} k = 0$，且$\operatorname{im} i = \ker j = D$。所以$i$是同构，导出偶对就是该偶对本身。
2. $ke = 4 = i^2(1)$在$\mathbb{Z}/8$中。所以$d_1 = d_2 = 0$，且$d_3e = [j(1)] = f$。
3. 一种顺序是$x_2, y_2, x_1, y_1, y_1', x_0, x_0', y_0$。向量是$dx_1 = y_1$，最后一项是$y_1$；然后是$dx_0 = y_2 + y_1$，最后一项相同，相减后变为$y_2$，得到$dx_0' = y_1'$。偶对是$(x_1, y_1)$、$(x_0, y_2)$和$(x_0', y_1')$，分别对应$d_0$、$d_2$和$d_1$。
:::

::: answer chk:spsq-convergence
1. $\dim H^n$是所有$\dim E_\infty^{p,q}$取$p + q = n$之和，且$E_\infty^{p,q}$是$E_2^{p,q}$的子商。对所有$n$都相等意味着$E_\infty = E_2$，所以所有$d_r$都是$0$。
2. $E_\infty^{1,0} = E_2^{1,0}$和$E_\infty^{0,1} = \ker(d_2\colon E_2^{0,1} \to E_2^{2,0})$。因此需要$E_2^{1,0}$、$E_2^{0,1}$、$E_2^{2,0}$以及这个$d_2$。
3. 对所有$(p, q) \neq (0, 0)$有$E_\infty^{p,q} = 0$。
:::

::: answer chk:spsq-five-term
1. $E_2^{1,0} = 0$，且$d_2\colon E_2^{0,1} \to E_2^{2,0}$是同构。
2. $0 \to E_2^{0,0} \to H^0 \to 0 \to E_2^{1,0} \to H^1 \to E_2^{0,1} \to E_2^{2,0} \to H^2 \to E_2^{1,1} \to \cdots$。从$E_2^{1,0}$到$H^2$的这个序列就是五项序列。
3. 唯一的非零微分是$d_2\colon E_2^{0,2} \to E_2^{2,1}$。如果它为$0$，则$H^0, H^2, H^3$的维度是$1, 2, 1$。如果它的秩为$1$，则其维度是$1, 1, 0$。其他所有$H^n$都是$0$。
:::

::: answer chk:spsq-extension
1. $F^1H^2$是$\mathbb{Z}/3$被$\mathbb{Z}$扩张的结果，所以它是$\mathbb{Z}$或$\mathbb{Z} \oplus \mathbb{Z}/3$。下一步得到$\mathbb{Z}$、$\mathbb{Z} \oplus \mathbb{Z}/2$、$\mathbb{Z} \oplus \mathbb{Z}/3$和$\mathbb{Z} \oplus \mathbb{Z}/6$。这四种情况都会出现：取$\mathbb{Z} \oplus \mathbb{Z}/a$，其中$a \mid 6$，再取由$(6/a, 1)$生成的子群。商群的阶为$6$，且它是循环群，因为$(1, 0)$的类生成它。
2. 位于$(0, 2)$处的$\mathbb{Z}$层是商，且是投射的。所以$H^2 \cong \mathbb{Z} \oplus \mathbb{Z}/2$。
3. $d_r(x^2) = d_r(x)x - xd_r(x) = 0$.
:::

## 习题

::: solution exr:spsq-target
1. 是$(2 + 3, 5 - 2) = (5, 3)$。
2. $d_4$，因为$p$增长了$4$，而$q$减少了$3$。
3. 是$(5 - 3, 3 + 2) = (2, 5)$。
:::

::: solution exr:spsq-one-row
对于$r \geq 2$，微分$d_r$把行改变$1 - r \neq 0$，所以它的源或靶是$0$。因此$E_\infty = E_2$。$H^n$的对角线上只有一个位置可能非零，即$(n - b, b)$。由@prop:spsq-no-extension（第一部分）可知$H^n \cong E_2^{n-b,b}$，其证明在每个阿贝尔范畴中都成立。
:::

::: solution exr:spsq-last-page
$d_r$从$(3 - r, r - 1)$到达$(3, 0)$，而$3 - r \geq 0$给出$r \leq 3$。所以最后一个是$d_3$，来自$(0, 2)$。所有从$(3, 0)$出发的微分都落在$0$行以下。所以$E_4^{3,0} = E_\infty^{3,0}$。
:::

::: solution exr:spsq-checkerboard
非零位置的$p$和$q$都是偶数，所以$p + q$是偶数。每个$d_r$使$p + q$增加$1$，所以它的源或靶是$0$。因此$E_\infty = E_2$。对奇数$n$，$\dim H^n = \sum_{p+q=n} \dim E_2^{p,q}$等于$0$。
:::

::: solution exr:spsq-edge
所有从$(n, 0)$出发的微分都终止于负行。所以$Z_\infty^{n,0} = E_2^{n,0}$，且$E_\infty^{n,0} = E_2^{n,0}/B_\infty^{n,0}$。由于$F^{n+1}H^n = 0$，我们有$E_\infty^{n,0} \cong F^nH^n \subseteq H^n$。复合映射$E_2^{n,0} \to E_\infty^{n,0} \cong F^nH^n \to H^n$的核是$B_\infty^{n,0}$，像是$F^nH^n$。

所有到达$(0, n)$的微分都来自负列。因此$B_\infty^{0,n} = 0$，且$E_\infty^{0,n} = Z_\infty^{0,n} \subseteq E_2^{0,n}$。由于$F^0H^n = H^n$，我们有$H^n/F^1H^n \cong E_\infty^{0,n}$。复合映射$H^n \to H^n/F^1H^n \cong Z_\infty^{0,n} \to E_2^{0,n}$的核是$F^1H^n$，像为$Z_\infty^{0,n}$。
:::

::: solution exr:spsq-two-columns
对于$r \geq 2$，微分$d_r$使列改变$r$，所以它的源或靶是$0$。因此$E_\infty = E_2$。$H^n$的层除$p = 0$和$p = 1$外都是$0$。所以$F^0H^n = H^n$和$F^2H^n = 0$，而$0 \to F^1H^n \to H^n \to H^n/F^1H^n \to 0$是序列@eq:spsq-two-columns。

以列$0$和$2$而言，微分$d_2\colon E_2^{0,q} \to E_2^{2,q-1}$可以不为零。则$H^n$是$\ker(d_2\colon E_2^{0,n} \to E_2^{2,n-1})$由$\operatorname{coker}(d_2\colon E_2^{0,n-1} \to E_2^{2,n-2})$的扩张。
:::

::: solution exr:spsq-euler
1. 固定$r$，令$E_r^n = \bigoplus_{p+q=n} E_r^{p,q}$。这是一个有界复形，微分是$d_r$，上同调是$E_{r+1}^n$。由@prop:chcx-euler可知，两者的欧拉示性数相同。只有有限多个位置非零，因此当$r$很大时有$E_r = E_\infty$。最后有$\dim H^n = \sum_{p+q=n} \dim E_\infty^{p,q}$，因为沿滤过的各层维数相加。
2. $\sum_{p,q} (-1)^{p+q} \dim A^p \dim B^q = \left( \sum_p (-1)^p \dim A^p \right) \left( \sum_q (-1)^q \dim B^q \right)$.
:::

::: solution exr:spsq-homology-five
微分$d^r$从$(p, q)$到$(p - r, q + r - 1)$。在$(1, 0)$处既无映射进入也无映射离开，所以$E^\infty_{1,0} = E^2_{1,0}$。在$(0, 1)$处只有从$(2, 0)$来的$d^2$进入，没有映射离开。在$(2, 0)$处只有这个$d^2$离开，没有来自负行的映射进入。所以$E^\infty_{0,1} = \operatorname{coker} d^2$和$E^\infty_{2,0} = \ker d^2$。

$H_1$的滤过得到$0 \to E^\infty_{0,1} \to H_1 \to E^\infty_{1,0} \to 0$。$H_2$的上层是$H_2/F_1H_2 \cong E^\infty_{2,0} = \ker d^2$。因此$H_2 \to E^2_{2,0}$的像是$\ker d^2$，$E^2_{0,1} \to H_1$的核是$\operatorname{im} d^2$，其余部分构成短正合序列。
:::

::: solution exr:spsq-injective-couple
1. $\operatorname{im} k = \ker i = 0$，所以$k = 0$和$d = 0$。然后$E' = E$。映射$i'$是$i$的限制，因此也是单射，我们可以重复这一过程。最后$\operatorname{im} j = \ker k = E$和$\ker j = iD$，所以$E \cong D/iD$。
2. $E_r = K[t]/(t^2)$ 对所有 $r$，加上 $d_r = 0$。
3. 然后 $\ker j = D$，所以 $j = 0$ 和 $d = 0$。$k$ 的核是 $\operatorname{im} j = 0$，所以 $E \cong \ker i$。导出对是 $(D, E, i, j', k)$ 与 $j'(ix) = [jx] = 0$，所以它就是对本身。所有页面都是 $\ker i$。
:::

::: solution exr:spsq-order
1. 子商群的阶整除群的阶。所以$\lvert E_\infty^{p,q} \rvert$整除$\lvert E_2^{p,q} \rvert$，由@prop:spsq-no-extension可知$\lvert H^n \rvert$是$\lvert E_\infty^{p,q} \rvert$对$p + q = n$求和得到的。
2. 若$d_2 = 0$，则$H^2 = \mathbb{Z}/2$，且$H^1$的层是$\mathbb{Z}/4$和$\mathbb{Z}/3$。它们的阶互素，所以$H^1 \cong \mathbb{Z}/12$。若$d_2 \neq 0$，则它是满射，核的阶为$2$。于是$H^2 = 0$和$H^1 \cong \mathbb{Z}/6$。
:::

::: solution exr:spsq-one-step
对于$r = 1$，该命题是$E_1 = k^{-1}(D)/j(0) = E$。假设它对$r$成立，其中$D_r = i^{r-1}D$，$i_r$是$i$的限制，$j_r(i^{r-1}x) = [jx]$和$k_r[e] = ke$。则$D_{r+1} = i(i^{r-1}D) = i^rD$。

设$e \in k^{-1}(i^{r-1}D)$，并设$ke = i^{r-1}x$。则$d_r[e] = j_rk_r[e] = [jx]$。这就是$d_r$的规则。

*核。* $[jx] = 0$意味着$jx \in j(\ker i^{r-1})$。这等价于$x \in \ker i^{r-1} + \ker j = \ker i^{r-1} + iD$，也就是$i^{r-1}x \in i^rD$。所以$\ker d_r$由$k^{-1}(i^rD)$的类构成。

*像。* 出现的元素$x$是满足$i^{r-1}x \in \operatorname{im} k = \ker i$的那些，所以$x \in \ker i^r$。$d_r$的像由$j(\ker i^r)$的类构成。

所以$E_{r+1} = k^{-1}(i^rD)/j(\ker i^r)$。由@eq:spsq-derived，有$j_{r+1}(i^rx) = [j_r(i^{r-1}x)] = [jx]$和$k_{r+1}[e] = ke$。
:::

::: solution exr:spsq-limit-iso
1. 设 $E = 0$ 和 $H = 0$。对每个 $r \geq 2$，令 $E'$ 在 $(0, 2r)$ 和 $(r, r + 1)$ 处有两组类，且 $d_r$ 相连。这是如同命题 @prop:spsq-adapted 证明中的谱序列的直接和。则 $E_r' \neq 0$ 对所有 $r$ 成立，但 $E_\infty' = 0$ 和 $H' = 0$ 不成立。因此 $h = 0$ 是同构，而无 $f_r$ 是单射。
2. 设$H^1 = H'^1 = K$和$h = 1$。设$F^1H^1 = 0$，但$F^1H'^1 = H'^1$和$F^2H'^1 = 0$。其余群及所有微分均为$0$。则$h$保持滤过。页面$E$在$(0, 1)$处有$K$，而$E'$在$(1, 0)$处有$K$。因此$f_\infty = 0$。
3. @thm:spsq-mapping的证明表明，$F^pH^n \to F^pH'^n$对所有$p$都是上同态。它也是单射，因为$h^n$是单射。因此，$h^n$给出了所有$F^pH^n$与$F^pH'^n$之间的同构，从而也给出了所有层之间的同构。
:::

::: solution exr:spsq-seven-term
模去$E_2^{2,0}$后，它就是@thm:spsq-five-term。由@prop:spsq-edge、$N = F^1H^2$及$E_2^{2,0} \to H^2$可知，其像为$F^2H^2 \subseteq N$。因此序列在$E_2^{2,0}$处正合。

在$(1, 1)$处没有映射到达，因为源项位于负列。只有$d_2$到$(3, 0)$有映射离开，因为$d_3$会终止于行$-1$。所以$N/F^2H^2 \cong E_\infty^{1,1} = \ker(d_2\colon E_2^{1,1} \to E_2^{3,0})$。态射$N \to E_\infty^{1,1} \subseteq E_2^{1,1}$的核是$F^2H^2$，它是$E_2^{2,0}$的像，其像为$\ker d_2$。这正是$N$处和$E_2^{1,1}$处的正合性。
:::

::: solution exr:spsq-bockstein-torsion
1. 记$D^n = H^n(C)$。映射$i$和$j$保持次数，而$k$把次数提高$1$。在@eq:spsq-explicit中，分母位于$\operatorname{im} j = \ker k$。因此，次数为$n$的$E_r$有子空间
$$ jD^n/j(\ker i^{r-1}) \cong D^n/(\ell D^n + \ker \ell^{r-1}) $$
以及商$\operatorname{im} k \cap \ell^{r-1}D^{n+1} = {}_\ell D^{n+1} \cap \ell^{r-1}D^{n+1}$。两者都与直和相容，因此只需考察一个循环和项。

一个直和项$\mathbb{Z}$给出$\mathbb{Z}/\ell$在第一群中，而在$0$第二群中。一个阶与$\ell$互素的有限直和项$0$在两者中都给出$\mathbb{Z}/\ell^s$设该直和项为$r > s$那么$\ell^{r-1}$会零化它，且两个群都是$0$如果$r \leq s$那么$\ker \ell^{r-1}$由$\ell^{s-r+1}$生成，而它是$\ell$的倍数。所以第一群是$\mathbb{Z}/\ell$阶为$\ell$的元素是$\ell^{s-1}$的倍数，而$\ell^{r-1}$是$\mathbb{Z}/\ell$的倍数。所以第二群是
2. 设$\rho_r^n$为这个秩。则$\dim E_r^n - \dim E_{r+1}^n = c_r^n + c_r^{n+1} = \rho_r^{n-1} + \rho_r^n$。和项$\mathbb{Z}/\ell^r$属于$D^{n+1}$，给出$e$，其中含有$ke = \ell^{r-1}x$，$x$生成它，且$d_r[e] = [jx] \neq 0$。对于不同的和项，这些值线性无关。因此$\rho_r^n \geq c_r^{n+1}$对所有$n$成立，对和的等式给出相等。
3. 所有$H^n(C)$的秩，以及满足$s \geq 1$的所有数$c_s^n$。因此它们确定了$H^n(C)$，只差阶与$\ell$互素的有限和项。
:::

::: solution exr:spsq-realize
1. 给定谱序列。在每一个位置，$\dim E_r - \dim E_{r+1}$是离开的$d_r$的秩加上到达的$d_r$的秩。秩为$m$的$d_r$是$m$对。在第一象限，每个位置上只有有限多个$r \geq 2$起作用，因此该和是良定义的。反之，设$e_2 = e_\infty + \text{pairs}$。对每一对，取一个复形$x \mapsto y$，其层为$p$和$p + r$，并对$e_\infty$的每一个单位取一个元素，其微分为$0$。由@prop:spsq-adapted的证明可知，直和具有这两个页。它在每个总次数上都是有限的，因此收敛。
2. $e_2(0, 0) = e_2(1, 0) = 1$，而在其他地方为$0$。这两个位置的双次数为$0$和$1$，但只有$d_1$能把它们连接起来。
3. 起点：$H^1 = \ker d_2$和$H^2 = \operatorname{coker} d_2$是同态$d_2\colon E_2^{0,1} \to E_2^{2,0}$的起点，且每个同态都会出现。（取一个具有这两个群以及层$0$和$2$的复形。）因此要问的是两个群之间同态的所有核与余核。在$E_2^{1,0}$时，群$H^1$是$\ker d_2$被$E_2^{1,0}$扩张的扩张，第五章用$\operatorname{Ext}^1$描述这些扩张。
:::

::: solution exr:spsq-conditional
1. $E_1^{p,-p} = \ell^p\mathbb{Z}/\ell^{p+1}\mathbb{Z} \cong \mathbb{Z}/\ell$，其中$p \geq 0$。所有类的总次数为$0$，因此所有微分都是$0$，且所有页都相等。群$\ell^p\mathbb{Z}$在包含关系下的极限是它们的交集，即$0$。对于导出极限，使用塔的正合序列$0 \to \ell^p\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/\ell^p \to 0$。由@eq:drvf-lim-sequence，
$$ 0 \to \mathbb{Z} \to \mathbb{Z}_\ell \to R^1\lim_p \ell^p\mathbb{Z} \to 0 , $$
因为常数塔的$R^1\lim$是$0$。所以$R^1\lim_p \ell^p\mathbb{Z} \cong \mathbb{Z}_\ell/\mathbb{Z} \neq 0$。
2. $\ell^p\mathbb{Z}_\ell$的交集是$0$。在$\mathbb{Z}_\ell$的同一正合序列中，映射$\mathbb{Z}_\ell \to \lim \mathbb{Z}_\ell/\ell^p\mathbb{Z}_\ell$是同构，因此$R^1\lim = 0$。在第$1$页，该映射是同构$\ell^p\mathbb{Z}/\ell^{p+1}\mathbb{Z} \to \ell^p\mathbb{Z}_\ell/\ell^{p+1}\mathbb{Z}_\ell$。在上同调上它是$\mathbb{Z} \to \mathbb{Z}_\ell$，不是满射。滤过不是有限的，因此这两个序列在@def:spsq-convergence的意义下都不收敛。
3. 指南。Boardman 在每一页附上$Z_r$在每一个位置的群的导出极限，并称之为$RE_\infty$。他的定理7.1指出，条件收敛与$RE_\infty = 0$一起推出强收敛。这意味着层是$E_\infty$，且滤过的交集为$0$，导出极限为$0$。如果所有$E_1^{p,q}$都是有限的，那么每个位置上的$Z_r$在$r$较大时变为常数，因此由@prop:drvf-mittag-leffler可知导出极限为$0$。在第1部分中也有$RE_\infty = 0$，但收敛不是条件收敛。
:::

::: solution exr:spsq-compute-random
随机配对，使各层不递减且次数相差$1$。然后通过步$v_i \mapsto v_i + v_h$更换基，其中$v_h$在同一次数且在同一层或更晚的层。函数`random`在`examples/A10/spsq`的测试中做到这一点。消元之后，对每个$r$统计没有与差值小于$r$的配对相关的基元素。第$6$页是极限，因为没有差值大于$5$。其维数是$60 - 2\operatorname{rank} d$，即上同调维数之和。
:::

::: solution exr:spsq-lean-row
如果源或目标不在行$0$，则它是零对象。如果两者都在行$0$，则$(p', q') = (p, q) + (2, -1)$为假，且微分是$0$，因为复形的形状在那里没有箭头。

```lean
import Mathlib

open CategoryTheory Limits

example {C : Type*} [Category C] [Abelian C]
    (E : E₂CohomologicalSpectralSequence C)
    (h : ∀ pq : ℤ × ℤ, pq.2 ≠ 0 → IsZero ((E.page 2).X pq))
    (pq pq' : ℤ × ℤ) : (E.page 2).d pq pq' = 0 := by
  by_cases h1 : pq.2 = 0
  · by_cases h2 : pq'.2 = 0
    · refine (E.page 2).shape _ _ fun hr => ?_
      have h3 := congrArg Prod.snd (show pq + (2, 1 - 2) = pq' from hr)
      simp [h1, h2] at h3
    · exact (h _ h2).eq_of_tgt _ _
  · exact (h _ h1).eq_of_src _ _
```
:::

---
title: 答案与解法
---

## 自我检测

::: answer chk:dbcx-opening
1. 在$s$处有$d_{II}d_Is = d_{II}t = g$和$d_Id_{II}s = d_Ih = g$。在$y$处有$d_{II}d_Iy = d_{II}w = 0$和$d_Id_{II}y = d_Iu = 0$。
2. 例如$x, u, y, w$和$a, v$。则在两种顺序下都剩下$e$和$b$。
3. 先按列得到$e, x, a, w$，与之前相同。先按行得到$e, y, w, b$，而$d_{II}y = u$不再有任何类。所以两种计数都是$4$。总上同调的维数是$1, 1, 2, 0, 0$，类包括$e$、$x + y$、$w$和$a + b$。
:::

::: answer chk:dbcx-filtered
1. 从$E_1$页开始的所有页面，因为$d$在每一层上都是同构的。
2. 在前几页中，对于$r = 0$它给出$dF^{p+1}C \subseteq F^{p+1}C$，对于$r = 1$它给出$F^{p+1}C \subseteq Z_1^p$。
3. 各层为 $0, 1, 2$。每层中为 $d_0$，从 $0$ 到 $1$ 以及从 $1$ 到 $2$ 为 $d_1$，从 $0$ 到 $2$ 为 $d_2$。
:::

::: answer chk:dbcx-double
1. 位于网格位置$(1, 3)$。微分$d_2$到达位置$(5, 0)$，即网格位置$(0, 5)$。
2. 它是$0$，因为$d_{II} = 3$在$\mathbb{Q}$上是同构。
3. 两行中都是$d_1$，而$d_2$从第$1$行到第$0$行。微分$d_r$向下经过$r - 1$行。
:::

::: answer chk:dbcx-uses
1. $a_3$仍是满射。$\operatorname{coker} a_3$所在的位置只与从$d_2$到$\ker a_5 = 0$的映射相接。$a_3$的核现在可以从$\operatorname{coker} a_1$被击中。
2. 该复形位于半平面$q \geq 0$内，但列$0$只有一个非零项，所以它不是正合的。行是正合的，但没有$p_0$。而对角线$p + q = 0$是无限的。
3. 第二个序列只保留网格中满足$p = 0$的位置。因此$H^n(\operatorname{Tot}(C))$是这样一个复形的上同调：其项为$\ker(d_I\colon C^{0,q} \to C^{1,q})$，微分为$d_{II}$。
:::

::: answer chk:dbcx-change-rings
1. $S = R[t]$在$R$上是自由的，所以只剩下第$0$行。它说明：对每个$R[t]$-模$B$，都有$\operatorname{Tor}_n^R(A, B) \cong \operatorname{Tor}_n^{R[t]}(A[t], B)$。
2. 内部次数分别为$m$和$m + 1$。现在$\operatorname{Tor}_1^R(k, S)$在内部次数$m$处是$k$，而$\operatorname{Tor}_n^S \cong \operatorname{Tor}_{n-2}^S$相差一个$m$的平移。
3. 它是$0 \to \operatorname{Ext}_S^1(A, \operatorname{Hom}_R(S, B)) \to \operatorname{Ext}_R^1(A, B) \to \operatorname{Hom}_S(A, \operatorname{Ext}_R^1(S, B)) \to \operatorname{Ext}_S^2(A, \operatorname{Hom}_R(S, B)) \to \operatorname{Ext}_R^2(A, B)$。
:::

::: answer chk:dbcx-kunneth
1. 这一页只有第$0$行，定理说$H_n(C \otimes_R N) = \operatorname{Tor}_n^R(M, N)$。这正是定义。
2. $\mathbb{Z}/4$对自身是自由的。因此，该页仅有$(0, 0)$和$(0, 1)$两个位置，对应群$H_0(C)$和$H_1(C)$。
3. 所有$E^2_{p,q}$都是$0$，且该序列收敛。
:::

::: answer chk:dbcx-fails
1. $\mathbb{Z}/2$对于$n \geq 0$，而$0$对于$n < 0$。第一个序列与之前相同，只保留满足$p \geq 0$的列。现在所有对角线都是有限的，所以两个总复形一致。行在$p = 0$处不再正合。
2. $d(2^p) = 2^{p+2}$。所以$E_1 = E_2$，对每个$p \geq 0$，在两个次数上都是$\mathbb{Z}/2$。映射$d_2$是从次数$0$的层$p$到次数$1$的层$p + 2$的同构。在$E_3 = E_\infty$上，剩下次数$1$的层$0$和$1$。这是对的：$H^0(C) = 0$和$H^1(C) = \mathbb{Z}/4$。
3. 定理要求存在$p_0$，使得$C^{p,q} = 0$对所有$p < p_0$成立，但这样的元素不存在。
:::

## 练习题

::: solution exr:dbcx-subcomplex
$E_1^{0,q} = H^q(C/B)$和$E_1^{1,q} = H^{q+1}(B)$。由@prop:dbcx-first-differential可知，$d_1$是连接映射$\delta\colon H^q(C/B) \to H^{q+1}(B)$。第$E_2 = E_\infty$页有$\ker \delta$和$\operatorname{coker} \delta$。因此存在精确序列
$$ 0 \to \operatorname{coker}\big(H^{n-1}(C/B) \to H^n(B)\big) \to H^n(C) \to \ker\big(H^n(C/B) \to H^{n+1}(B)\big) \to 0 . $$
它们连在一起，就是$0 \to B \to C \to C/B \to 0$的长正合序列。
:::

::: solution exr:dbcx-square
列的微分是$0$，所以${}^{I}E_1 = C$。然后${}^{I}E_2$在$(0, 1)$和$(1, 1)$处有$k$。对于第二个序列，行的上同调在相同的网格位置是$k$，且${}^{II}E_1 = {}^{II}E_2$在位置$(1, 0)$和$(1, 1)$处有$k$。在这两种情况下，$H^1$和$H^2$的维数都是$1$。
:::

::: solution exr:dbcx-one-row
从第$1$页起，第二个序列中，${}^{II}E_1^{0,n} = H_I^{n,0}(C)$是所在行的上同调，别无其他。从第$2$页起，第一个序列中，${}^{I}E_1^{p,0} = C^{p,0}$，其中$d_1 = d_I$；而${}^{I}E_2^{p,0}$是所在行的上同调。
:::

::: solution exr:dbcx-brutal
层$p$在$p$次上是$C^p$。所以对$q \neq 0$，有$E_1^{p,0} = C^p$和$E_1^{p,q} = 0$。对$x \in C^p$，有$d_1x = dx$。因此$E_2^{p,0} = H^p(C)$，这就是极限。
:::

::: solution exr:dbcx-snake
将$A, B, C$放入第$0$行，将$A', B', C'$放入第$1$行，列号为$1, 2, 3$，其中$d_{II} = a, b, c$。这些行除$A$和$C'$两处外都是正合的。因此第二个序列只有在总次数$1$和$4$处，以及$H^2 = H^3 = 0$处有非零项。

第${}^{I}E_1$页的核在第$0$行，余核在第$1$行。唯一可能的$d_2$从$(1, 1)$指向$(3, 0)$。位置$(2, 0)$和$(2, 1)$（均属于${}^{I}E_2$）保留下来，其总次数分别为$2$和$3$。所以它们是$0$，核序列和余核序列都在中间正合。位置$(1, 1)$和$(3, 0)$的总次数为$2$和$3$，必然消失。所以
$$ d_2\colon \ker(\operatorname{coker} a \to \operatorname{coker} b) \to \operatorname{coker}(\ker b \to \ker c) $$
是一个同构。设$w \in A'$，且$f'w = by$。由@prop:dbcx-staircase和$p = 1$，得$d_2[w] = -[gy]$。连接同态把$gy$映到$[w]$。所以它是$-d_2^{-1}$，而且长序列在$\ker c$处和在$\operatorname{coker} a$处都正合。
:::

::: solution exr:dbcx-truncation
$\tau^{\leq n}C$在$i < n$时是$C^i$，在$i = n$时是上循环，在$i > n$时为$0$。因此$\tau^{\leq -p-1}C \subseteq \tau^{\leq -p}C$。包含映射在$H^i$上是同构，当$i < -p$时如此；并且只有较大的那个在度$-p$上有上同调，它是$H^{-p}(C)$。所以层$p$只在度$-p$上有上同调$H^{-p}(C)$，在$q = -2p$时是$E_1^{p,q} = H^{-p}(C)$，其余情形为$0$。非零位置的总次数为$-p$。微分$d_r$进入层$p + r$，并到达总次数$-p + 1$。那里的位置是$0$，因为$-p + 1 \neq -p - r$。
:::

::: solution exr:dbcx-first-differential
设$x \in F^pC^n$，且$dx \in F^{p+1}C$。它在$F^pC/F^{p+1}C$中的类是上循环$\bar{x}$。对于@eq:dbcx-two-layers的连接同态，把$\bar{x}$提升为$x$在$F^pC/F^{p+2}C$中的类，再作用$d$。结果是$dx$在$F^{p+1}C/F^{p+2}C$中的类。而按定义$d_1[x] = [dx]$。
:::

::: solution exr:dbcx-resolution-each
（a）$C$的列只在第$0$行有上同调，且在那里就是$M^p$。所以$\eta$和$\varepsilon$在${}^{I}E_1$上是同构。在第1部分中，两个双复形都在$q < 0$时等于$0$。所以由@thm:dbcx-double的证明，${}^{I}F$下方有界。在第2部分中，当$p > p_0$时，有${}^{I}F^p = 0$。两部分的滤过都是穷尽的，因为我们取直和。所以@prop:dbcx-comparison适用。

(b) 每一列中，复形$\cdots \to \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \to M^p \to 0$对$M^p = \mathbb{Z}/2$是正合的。$d_I = 2$在$M$上诱导的微分是$0$，所以对所有$p$，有$H^p(M) = \mathbb{Z}/2$。$C$的各行是正合的，并且对$p > 0$，有${}^{II}F^p = 0$。所以由@thm:dbcx-bounded-below，第二个序列收敛到$H(\operatorname{Tot}^{\oplus}(C))$，而这就是$0$。所以$\varepsilon$不是拟同构。
:::

::: solution exr:dbcx-tor-z4
设$R = \mathbb{Z}$，$x = 4$，$S = \mathbb{Z}/4$。我们有$\operatorname{Tor}_0^{\mathbb{Z}} = \operatorname{Tor}_1^{\mathbb{Z}} = \mathbb{Z}/2$，其余项都是$0$。序列的末端是
$$ 0 \to \operatorname{Tor}_2^S \to \operatorname{Tor}_0^S \to \operatorname{Tor}_1^{\mathbb{Z}} \to \operatorname{Tor}_1^S \to 0 . $$
这里$\operatorname{Tor}_1^{\mathbb{Z}}$和$\operatorname{Tor}_1^S$的阶都是$2$，所以它们之间的映射是同构，而它之前的映射是$0$。因此$\operatorname{Tor}_2^S \cong \operatorname{Tor}_0^S = \mathbb{Z}/2$。对于$n \geq 3$，两边在$\mathbb{Z}$上的群都是$0$，所以$\operatorname{Tor}_n^S \cong \operatorname{Tor}_{n-2}^S$。所有群都是$\mathbb{Z}/2$。
:::

::: solution exr:dbcx-page-one
取满足$i \geq p$的$F^iC$，对$F^pC$进行滤过。它的层在$i \geq p$时是$F^iC/F^{i+1}C$，在$i < p$时是$0$。所以$f$在$F^pC$和$F^pC'$的第一页上都是同构。这些滤过有界，所以@prop:dbcx-comparison适用。

设在度$0$和$1$上，$C$为$k \xrightarrow{1} k$，其中$F^1C$是度$1$的项；并设$C' = 0$。则$d_1$是同构，且对两者都有$E_2 = 0$。但$F^1C$在度$1$上的上同调是$k$。
:::

::: solution exr:dbcx-couple-agrees
这里$D$由$H(F^pC)$组成，$E$由$H(F^pC/F^{p+1}C)$组成。映射$k$把$c \in F^pC$的类（满足$dc \in F^{p+1}C$）映到$[dc] \in H(F^{p+1}C)$。我们在$E_1^p = Z_1^p/(F^{p+1}C + dF^pC)$中计算@eq:spsq-explicit的两部分。

*分子。* 来自$H(F^{p+r}C)$的$k[c]$，恰好当$dc = y + db$，其中$y \in F^{p+r}C$，且$b \in F^{p+1}C$。这时$c - b \in Z_r^p$与$c$属于同一类。所以分子是$Z_r^p$的像。

*分母。* 满足$z \in F^pC$的类$[z]$在$H(F^{p-r+1}C)$中映到$0$，恰好当$z = db$，其中$b \in F^{p-r+1}C$。这些正是$b \in Z_{r-1}^{p-r+1}$。所以分母是$dZ_{r-1}^{p-r+1}$的像。

*商。* 它是$Z_r^p$模去$\big(Z_r^p \cap (F^{p+1}C + dF^pC)\big) + dZ_{r-1}^{p-r+1}$。由于$dF^pC \subseteq Z_r^p$，交集为$Z_{r-1}^{p+1} + dF^pC$。而$F^pC \subseteq Z_{r-1}^{p-r+1}$。所以商是@eq:dbcx-page。

*微分。* 对$c \in Z_r^p$，类$k[c] = [dc]$是$[dc] \in H(F^{p+r}C)$在$i^{r-1}$下的像。映射$j$把后者送到$dc$的类。所以在两种描述中都是$d_r[c] = [dc]$。
:::

::: solution exr:dbcx-ext-second
设$P \to A$是$R$上的投射分解，$B \to J$是$S$上的内射分解。令
$$ C^{p,q} = \operatorname{Hom}_R(P_q, J^p) = \operatorname{Hom}_S(S \otimes_R P_q, J^p) . $$
函子$\operatorname{Hom}_S(-, J^p)$是正合的。所以列$p$的上同调是$\operatorname{Hom}_S(\operatorname{Tor}_q^R(S, A), J^p)$，且第一个序列具有习题中第$E_2$页。函子$\operatorname{Hom}_R(P_q, -)$是正合的。所以行$q$只在$p = 0$处有上同调$\operatorname{Hom}_R(P_q, B)$，极限是$\operatorname{Ext}_R^n(A, B)$。

如果$S$作为右$R$-模是平坦的，则$\operatorname{Ext}_R^n(A, B) \cong \operatorname{Ext}_S^n(S \otimes_R A, B)$。在@thm:dbcx-change-rings中，第一个模是$S$-模，而第二个模仅是$R$-模。这里情况正好相反。
:::

::: solution exr:dbcx-power-series
在层$x^pk[x]/x^{p+1}k[x]$上，元素$1 - x$的作用是$1$。所以$E_1 = 0$。但$H^1(C) = k[x]/(1 - x) \cong k$。滤过是穷尽的，因为$\bigcap_p F^pC = 0$，并且它下方无界。在$k[[x]]$中，元素$1 - x$有逆元$1 + x + x^2 + \cdots$。所以复形是无环的，且页与极限一致。
:::

::: solution exr:dbcx-tensor
用$\otimes$表示滤过张量积。对于$x \in Z_r^i(C)$和$y \in Z_r^j(C')$，有$d(x \otimes y) = dx \otimes y \pm x \otimes dy \in F^{i+j+r}$。所以$x \otimes y \in Z_r^{i+j}$。我们证明$[x] \otimes [y] \mapsto [x \otimes y]$在$E_r$上良定义。如果$x \in Z_{r-1}^{i+1}$，则$x \otimes y \in Z_{r-1}^{i+j+1}$。如果$x = dz$，其中$z \in Z_{r-1}^{i-r+1}$，则
$$ dz \otimes y = d(z \otimes y) \mp z \otimes dy . $$
这里$z \otimes dy \in F^{i+j+1}$，而它的微分$dz \otimes dy$（差一个符号）在$F^{i+j+r}$中。所以$z \otimes dy \in Z_{r-1}^{i+j+1}$。接着$z \otimes y \in F^{i+j-r+1}$的微分在$F^{i+j}$中，所以它在$Z_{r-1}^{i+j-r+1}$中。$y$的情形相同。

由$d(x \otimes y)$的公式，这些映射与$d_r$交换。对$r = 0$，这个映射是同构：在每一度上，选取向量空间滤过的一个分裂。如果它对$r$是同构，那么由域上的Künneth定理（@thm:exto-kunneth），它对$r + 1$也是同构。
:::

::: solution exr:dbcx-triple
*起步。* 设微分是$C^{i,j,l}$上的$d_1, d_2, d_3$。则$D = d_1 + (-1)^id_2 + (-1)^{i+j}d_3$满足$DD = 0$。按$i$滤过。层$i$是双复形$C^{i,\bullet,\bullet}$的总复形（差符号）。所以$E_1$是这些总复形的上同调，其上带有$d_1$；每一个又有自己的两个序列。按$i + j$滤过，第一页是$H_3(C)$，即$d_3$的上同调；第二页是$d_1$和$d_2$在$H_3(C)$上形成的总复形的上同调。所以六种次序各给出一组群，它们是对极限的第一近似。例子取立方体、面、棱以及更长阶梯的和。
:::

::: solution exr:dbcx-formal
*良定义。* 我们有$d(xc - (-1)^{|a|}ay) = abc - abc = 0$。取另一个$x$或另一个$y$，只会加上$H(A)[c]$或$[a]H(A)$中的一个元素。用$a + ds$替换$a$。则$x + sb$取代$x$，上循环的变化是$sbc - (-1)^{|a|}ds\,y = -(-1)^{|a|}d(sy)$。$c$的情形相同。对$b + ds$，取$x + (-1)^{|a|}as$和$y + sc$。这时上循环不变。

*形式代数。* dg代数的拟同构把Massey乘积映到Massey乘积；它在$H$上是双射，所以在余类上也是双射。在$H(A)$中，有$d = 0$。如果$ab = bc = 0$，可以取$x = y = 0$，此时该乘积包含$0$。

*海森堡代数。* 这个复形是$\xi, \eta, \zeta$上的外代数，次数为$1$，带有$d\xi = d\eta = 0$和$d\zeta = -\xi\eta$。取$a = b = \xi$和$c = \eta$。则有$ab = 0$和$bc = \xi\eta = d(-\zeta)$。取$x = 0$和$y = -\zeta$，乘积是$-\xi\zeta$的类。空间$H^1$由$\xi$和$\eta$张成。因此$[a]H^1 + H^1[c]$由$\xi\eta$的类张成，该类为$0$。次数为$2$的上同调边界是$\xi\eta$的倍数，故有$[\xi\zeta] \neq 0$。马赛积不包含$0$。
:::

::: solution exr:dbcx-random
一个随机双复形由若干个方块、阶梯和单点组成，每个点用随机基表示。`examples/A10/dbcx/dbcx_test.go`中的测试在一个有$16$个点的网格中构造了$100$个这样的复形。在所有情况下，两个极限的维数都是$H^n(\operatorname{Tot}(C))$的维数。在$58$个复形中，两个序列之一有一个不为$0$的$d_2$；在$16$个复形中，有一个$d_3$。
:::

::: solution exr:dbcx-lean
设$D(a, b) = 0$。则$a = du$对某个$u$成立，且$d(b + fu) = db + fa = 0$。所以$b + fu = dv$，且$D(-u, v) = (a, b)$。另一包含关系是$DD = 0$。

```lean
import Mathlib

variable {A B : Type*} [AddCommGroup A] [AddCommGroup B]

def totalD (d : A →+ A) (e : B →+ B) (f : A →+ B) (x : A × B) : A × B :=
  (-d x.1, f x.1 + e x.2)

theorem total_exact {d : A →+ A} {e : B →+ B} {f : A →+ B}
    (hd : Function.Exact d d) (he : Function.Exact e e)
    (hf : ∀ a, f (d a) = e (f a)) :
    Function.Exact (totalD d e f) (totalD d e f) := by
  rintro ⟨a, b⟩
  constructor
  · intro h
    have h1 : d a = 0 := by simpa [totalD] using congrArg Prod.fst h
    have h2 : f a + e b = 0 := congrArg Prod.snd h
    obtain ⟨u, rfl⟩ := (hd a).1 h1
    obtain ⟨v, hv⟩ := (he (b + f u)).1 (by
      rw [map_add, ← hf, add_comm]; exact h2)
    exact ⟨(-u, v), by simp [totalD, hv]⟩
  · rintro ⟨⟨u, v⟩, h⟩
    have ha : a = -d u := (congrArg Prod.fst h).symm
    have hb : b = f u + e v := (congrArg Prod.snd h).symm
    have h1 : d (d u) = 0 := (hd _).2 ⟨u, rfl⟩
    have h2 : e (e v) = 0 := (he _).2 ⟨v, rfl⟩
    simp [totalD, ha, hb, h1, h2, hf]
```
:::

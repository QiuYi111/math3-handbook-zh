---
title: 有限域上GL2的特征标
---

A4 第 10.8 节数出了$\mathrm{GL}_2$在有限域上的共轭类。本节求出所有不可约特征及其次数。从三角矩阵群诱导，可得到其中的大部分；用 Mackey 公式判断哪些是不可约的，再用仿射群做一次计数，就得到其余的不可约特征。

始终，$F$是含有$q$个元素的有限域，$G = \mathrm{GL}_2(F)$的阶为$(q^2 - 1)(q^2 - q) = q(q - 1)^2(q + 1)$。

## 共轭类

依A4，@prop:canf-classes-gl2，$G$在四个家族中有$q^2 - 1$个类。@fig:mck-gl2-classes为$q = 5$绘制了它们。

| 族 | 代表 | 类数 | 类中元素个数 | 固定的直线 |
| --- | --- | --- | --- | --- |
| 标量 | $aI$ | $q - 1$ | $1$ | $q + 1$ |
| 一个块 | $J(a) = \begin{pmatrix} a & 1 \\ 0 & a \end{pmatrix}$ | $q - 1$ | $q^2 - 1$ | $1$ |
| 分裂 | $\operatorname{diag}(a, b)$, $a \ne b$ | $(q - 1)(q - 2)/2$ | $q(q + 1)$ | $2$ |
| 椭圆 | 在$F$中无特征值 | $q(q - 1)/2$ | $q(q - 1)$ | $0$ |

最后一列计数矩阵映射到自身的、经过 $0$ 的 $F^2$ 中的直线，即它的特征线。椭圆矩阵 $g$ 具有次数为 $2$ 的不可约特征多项式 $f$。环 $F[g]$ 同构于 $F[x]/(f)$，由 A4，它是一个有 $q^2$ 个元素的域，@prop:rquo-irreducible-maximal 与 @thm:rquo-adjoin-root。A4 中的证明表明 $g$ 的中心化子是 $F[g]^{\times}$，其阶为 $q^2 - 1$。因此，椭圆元素是有 $q^2$ 个元素的域 $E$ 中的一个非零元素，它通过乘法作用在 $E \cong F^2$ 上。

::: figure fig:mck-gl2-classes {fig=a8-mck-gl2-classes width=0.95}
含$5$个元素的域上$\mathrm{GL}_2$的$480$个元素，分成四条带，每条带对应一个族。每条带的宽度是其中元素的数量：$4 \cdot 1 = 4$个标量，$4 \cdot 24 = 96$个一个块，$6 \cdot 30 = 180$个分裂型，$10 \cdot 20 = 200$个椭圆型。带内的刻度把各个类分开。
:::

## 三角矩阵与直线

设$B$是$G$中上三角矩阵的子群，其阶为$q(q - 1)^2$。设$T$为对角矩阵，$U$为矩阵$\begin{pmatrix} 1 & b \\ 0 & 1 \end{pmatrix}$。映射$B \to T$保持对角元素，是一个同态，其核为$U$，因此$U$在$B$中是正规子群，且在$B/U \cong T$中也是正规子群。

群$G$作用在$F^2$中过$0$的$q + 1$条直线上，并且对这些直线是传递的。直线$L_0 = \langle e_1 \rangle$的稳定子是$B$。所以左陪集$xB$与直线$xL_0$一一对应，$\operatorname{Ind}_B^G 1$是作用在直线上的置换特征$\pi$（@prop:indr-induced-perm）。令$w = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$。

::: proposition prop:mck-bruhat (两个双陪集) {lean="none: the statement is a computation in GL2 over a finite field, which is long and left to a later pass"}
$G = B \sqcup BwB$，和 $B \cap wBw^{-1} = T$。
:::

::: proof
根据第6.1节，双陪集$B \backslash G/B$对应$B$在直线上的轨道。群$B$固定$L_0$。其余直线是$x \in F$的$\langle (x, 1) \rangle$，且$\begin{pmatrix} 1 & b \\ 0 & 1 \end{pmatrix}$把$\langle (x, 1) \rangle$映到$\langle (x + b, 1) \rangle$。所以$B$在这$q$条直线上是传递的，因而共有两个轨道。矩阵$w$把$L_0$映到$\langle e_2 \rangle \ne L_0$，所以$B$和$BwB$是两个双陪集。最后，$wBw^{-1}$是下三角矩阵构成的群，它与$B$的交集为$T$。
:::

@prop:mck-double-coset-size验证了大小关系：$|BwB| = |B|^2/|T| = q^2(q - 1)^2$，且$|B| + |BwB| = q(q - 1)^2(q + 1) = |G|$。@fig:mck-lines展示了$q = 5$的两个轨道。

::: figure fig:mck-lines {fig=a8-mck-lines width=0.8}
过$0$的$6$条直线（平面在$\mathbb{Z}/5$上），画成圆上的点：最上方是直线$L_0 = \langle (1, 0) \rangle$，其余直线是当$x = 0, \dots, 4$时的$\langle (x, 1) \rangle$。群$B$固定$L_0$。在$U$处填$b = 1$的矩阵按箭头所示，把其余五条直线循环移动。所以$B$有两个轨道，且$G = B \sqcup BwB$。
:::

## 斯坦伯格特征

对直线的作用是双传递的，因为$G$把每一对线性无关的向量映到任意另一对线性无关的向量。由@thm:indr-doubly-transitive，$\pi - 1$不可约，这与第5章的结论一致。

::: definition def:mck-steinberg (斯坦伯格特征)
$G$的**斯坦伯格表示**是特征为$\mathrm{St} = \pi - 1$的不可约表示，其中$\pi = \operatorname{Ind}_B^G 1$是在$q + 1$条直线上的置换特征。
:::

::: lean def:mck-steinberg
:::

::: proposition prop:mck-steinberg (斯坦伯格特征的值) {lean="none: the statement is a computation in GL2 over a finite field, which is long and left to a later pass"}
特征$\mathrm{St}$不可约，次数为$q$。它在标量、一块、分裂和椭圆类上的值分别是$q$、$0$、$1$和$-1$。
:::

::: proof
由上面的说明可知它不可约。值$\pi(g)$是被$g$固定的直线数，取自表格最后一列。再减去$1$。
:::

## 主系列

设$\alpha$和$\beta$是$F^{\times}$的线性特征标。则
$$ (\alpha \otimes \beta)\begin{pmatrix} a & b \\ 0 & d \end{pmatrix} = \alpha(a)\beta(d) $$
是$B$的线性特征标，因为三角矩阵乘积的对角线等于各对角线的乘积。它在$U$上取值为$1$。

::: definition def:mck-principal-series (主系列)
**主系列表示**$W(\alpha, \beta)$是$\operatorname{Ind}_B^G(\alpha \otimes \beta)$，次数为$[G : B] = q + 1$。我们也用$W(\alpha, \beta)$表示它的特征标。
:::

::: lean def:mck-principal-series
:::

::: theorem thm:mck-principal-series (主系列) {lean="none: the statement is a computation in GL2 over a finite field, which is long and left to a later pass"}
设$\alpha, \beta, \alpha', \beta'$是$F^{\times}$的线性特征标。

1. $\langle W(\alpha, \beta), W(\alpha', \beta') \rangle = [\alpha = \alpha', \beta = \beta'] + [\alpha = \beta', \beta = \alpha']$，其中$[\,\cdot\,]$是$1$当条件成立时，否则为$0$。
2. 若$\alpha \ne \beta$，则$W(\alpha, \beta)$不可约，且$W(\alpha, \beta) = W(\beta, \alpha)$。不同的集合$\{\alpha, \beta\}$对应不同的特征。
3. $W(\alpha, \alpha) = \alpha(\det) + \alpha(\det)\,\mathrm{St}$，且两项均不可约。
4. 对$g \in G$，$W(\alpha, \beta)(g) = \sum_L \alpha(\lambda_L)\beta(\det g/\lambda_L)$是对$g$固定的直线$L$求和，其中$\lambda_L$是$g$在$L$上的特征值。
:::

::: proof
第1部分：用@cor:mck-intertwining，取$H = K = B$和代表元$1, w$。$1$对应的项是$\langle \alpha \otimes \beta, \alpha' \otimes \beta' \rangle_B$。不同的线性特征标正交；由在$\operatorname{diag}(a, 1)$和$\operatorname{diag}(1, d)$处的值可知，$\alpha \otimes \beta = \alpha' \otimes \beta'$当且仅当$\alpha = \alpha'$且$\beta = \beta'$。对$w$，群$K_w$是$T$，且$w^{-1}\operatorname{diag}(a, d)w = \operatorname{diag}(d, a)$。所以${}^w(\alpha \otimes \beta)$在$T$上是$\beta \otimes \alpha$，$w$对应的项是$\langle \beta \otimes \alpha, \alpha' \otimes \beta' \rangle_T$，它等于$1$当且仅当$\beta = \alpha'$且$\alpha = \beta'$。

第2部分可由第1部分取@thm:chor-irreducibility得到。内积为$1$的两个不可约特征标相等。

第3部分：$\det$限制到$B$上为$ad$，所以$\alpha \otimes \alpha = \operatorname{Res}_B(\alpha \circ \det)$。由@prop:indr-push-pull，$W(\alpha, \alpha) = \alpha(\det) \cdot \operatorname{Ind}_B^G 1 = \alpha(\det)(1 + \mathrm{St})$。乘以$\alpha(\det)$（其绝对值为$1$）保持范数不变，所以$\alpha(\det)\mathrm{St}$不可约。

第4部分：陪集$xB$对应直线$L = xL_0$，且$x^{-1}gx \in B$当且仅当$g$固定$L$。此时矩阵$x^{-1}gx$是三角矩阵，其对角线为$\lambda_L$和$\det g/\lambda_L$。应用第6.2节的$(\ast)$。
:::

目前列表中已有$q - 1$个次数为$1$的特征标$\alpha(\det)$，$q - 1$个次数为$q$的特征标$\alpha(\det)\mathrm{St}$，以及$(q - 1)(q - 2)/2$个次数为$q + 1$的特征标$W(\alpha, \beta)$。它们互不相同。映射$\det$是到$F^{\times}$上的满射，所以不同的$\alpha(\det)$给出不同的特征标；由第1部分，不同的集合$\{\alpha, \beta\}$对应的特征标$W$没有共同的分量。总共有$(q - 1)(q + 2)/2$个特征标。共有$q^2 - 1$个类，所以还缺$q(q - 1)/2$个不可约特征标。

## 尖点特征

::: definition def:mck-cuspidal (尖点表示)
若$V$中没有非零向量被$U$固定，则$G$的不可约表示$V$称为**尖点表示**。
:::

::: lean def:mck-cuspidal
:::

::: theorem thm:mck-gl2-degrees (GL2 的不可约特征标) {lean="none: the statement is a computation in GL2 over a finite field, which is long and left to a later pass"}
群$G$有以下$q^2 - 1$个不可约特征标：

1. $q - 1$的字符$\alpha(\det)$，次数为$1$；
2. $q - 1$的字符$\alpha(\det)\mathrm{St}$，次数为$q$；
3. $(q - 1)(q - 2)/2$个特征标$W(\alpha, \beta)$，其中$\alpha \ne \beta$，次数为$q + 1$；
4. $q(q - 1)/2$个尖点特征标，每个次数为$q - 1$。
:::

::: proof
首先，不可约表示$V$是尖点表示当且仅当它的特征标不在列表1到3中。由$U$固定的向量空间$V^U$在$B$的作用下映射到自身，因为$U$是$B$的正规子群。若$V^U \ne 0$，则$B$通过阿贝尔群$B/U \cong T$作用在它上面，所以$V^U$中有一条直线在$B$下稳定。群$B$通过一个特征标$\alpha \otimes \beta$作用在它上面，所以由互反律，$V$是$W(\alpha, \beta)$的组分，从而在列表中。反之，若$V$是$W(\alpha, \beta)$的组分，则由互反律$\operatorname{Res}_B V$包含$\alpha \otimes \beta$，而它在$U$上为$1$。所以$V^U \ne 0$。

所以缺少的$q(q - 1)/2$个特征标正是尖点特征标。设$P$是矩阵$\begin{pmatrix} a & b \\ 0 & 1 \end{pmatrix}$构成的群。它通过$x \mapsto ax + b$把向量集合$(x, 1)$映到自身，所以$P \cong \operatorname{Aff}(F)$，其中$U$是平移。设$\chi$是尖点表示。由@prop:mck-affine-group，$P$的不可约特征标是$q - 1$个线性特征标，它们在$U$上为$1$，在$\psi_{q-1}$上没有取值规定。若这些$q - 1$个线性特征标中有一个是$\operatorname{Res}_P\chi$的组分，它就会给出一个被$U$固定的非零向量。所以$\operatorname{Res}_P\chi = m\,\psi_{q-1}$，其中$m \ge 1$，从而$\chi(1) \ge q - 1$。

现在来计数。由@cor:chor-sum-squares，尖点表示的次数满足
$$ \sum_{\chi \text{ cuspidal}}\chi(1)^2 = |G| - (q - 1)(1 + q^2) - \frac{(q - 1)(q - 2)}{2}(q + 1)^2 = \frac{q(q - 1)}{2}(q - 1)^2. $$
有$q(q - 1)/2$项，每项至少$(q - 1)^2$。所以每一项恰好是$(q - 1)^2$。
:::

对$q = 3$，四个族共有$2 + 2 + 1 + 3 = 8$个特征标，次数为$1, 1, 3, 3, 4, 2, 2, 2$，如第4章所示。对$q = 5$，它们共有$4 + 4 + 6 + 10 = 24$个特征标；对$q = 7$，共有$6 + 6 + 15 + 21 = 48$个。@fig:mck-gl2-degrees展示了各次数的平方如何填满$|G|$。对$q = 7$，$6 + 294 + 960 + 756 = 2016$。对$q = 2$，定理仍然成立，此时$G \cong S_3$。它唯一的尖点特征标次数为$1$：它就是符号特征标，不属于形式$\alpha(\det)$。

::: figure fig:mck-gl2-degrees {fig=a8-mck-gl2-degrees width=0.95}
$\mathrm{GL}_2$在各次数数为$3$、$5$、$7$的元素域上，次数平方和用长度为$|G| = 48$、$480$、$2016$的条形表示，每个都缩放到相同宽度。四部分分别是线性特征标、扭曲的斯坦伯格特征标、主系列和尖点特征标。对$q = 7$，四部分分别是$6$、$294$、$960$和$756$。
:::

## 计算次数

包`examples/A8/mackey`为素数$q$构建$G$，把它表示为$q^2 - 1$个非零向量的置换，并按照证明的步骤进行。

::: algorithm alg:mck-gl2 (GL2 在素域上的次数)
输入：一个素数$q \ge 3$。输出：主系列的特征标，以及尖点特征标的个数和次数。

1. 构建$G$和$B$，以及它们的类。
2. 对线性特征标$F^{\times}$的下标每一对$i \le j$，把$\alpha_i \otimes \alpha_j$从$B$诱导到$G$。对$i < j$，保留$W(\alpha_i, \alpha_j)$。对$i = j$，保留$\alpha_i(\det)$和$W(\alpha_i, \alpha_i) - \alpha_i(\det)$。
3. 验证保留的特征标是否两两标准正交。
4. 从$|G|$中减去它们次数的平方。尖点特征标的个数等于类的个数减去保留的个数。求出次数$d$，使得$d^2$乘以这个数等于剩余部分。
:::

```go file=examples/A8/mackey/mackey.go region=gl2
var irr [][]characters.Cyc
for i := range m {
    for j := i; j < m; j++ {
        ab := characters.FromPerm(clB, m, func(b groups.Perm) characters.Cyc {
            e := Entries(p, b)
            return lin(i, e[0][0]).Mul(lin(j, e[1][1]))
        })
        w := induce.Induce(cl, clB, in, ab)
        if i < j {
            irr = append(irr, w)
            continue
        }
        det := characters.FromPerm(cl, m, func(g groups.Perm) characters.Cyc { return lin(i, Det(p, g)) })
        st := make([]characters.Cyc, len(w))
        for c := range w {
            st[c] = w[c].Sub(det[c])
        }
        irr = append(irr, det, st)
    }
}
rest := int64(len(cl.G.Elems))
for _, chi := range irr {
    d, _ := chi[0].Rational()
    rest -= d.Num().Int64() * d.Num().Int64()
}
cusp := len(cl.Rep) - len(irr)
deg := int64(0)
for deg*deg*int64(cusp) < rest {
    deg++
}
```

这里，`lin(i, a)`是$\alpha_i(a) = \zeta^{i\ell}$，其中$a = r^{\ell}$，$r$是$F^{\times}$和$\zeta = e^{2\pi i/(q - 1)}$的最小生成元。函数`Entries`从排列还原出矩阵。步骤3的检查在列表之后进行，由函数`Principal`执行。测试确认：当$q = 3$时，次数为$1, 1, 2, 2, 2, 3, 3, 4$；当$q = 5$时，次数为$24$（$1$有四个，$4$有十个，$5$有四个，$6$有六个）；当$q = 7$时，次数为$48$。

::: check chk:mck-gl2
1. 求$q = 4$时的$|B|$、$|T|$和$|U|$，并验证$|B| = |T|\,|U|$。
2. 对@thm:mck-principal-series第4部分中的$a \ne b$，在$\operatorname{diag}(a, b)$处计算$W(\alpha, \beta)$。
3. 在含有$4$个元素的域上，$\mathrm{GL}_2$有多少个尖点特征？它们的度数是多少？
:::

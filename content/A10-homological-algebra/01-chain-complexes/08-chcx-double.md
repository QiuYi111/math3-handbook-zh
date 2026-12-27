---
title: 双复形
---

## 全复形

群 $A^i \otimes_R B^j$ 填满整个平面，每个方向上各有一个微分。

::: definition def:chcx-total (双复形与全复形)
加法范畴中的**双复形** $C$ 是指一族对象 $C^{p,q}$（对 $p, q \in \mathbb{Z}$），配有态射 $d_I\colon C^{p,q} \to C^{p+1,q}$ 和 $d_{II}\colon C^{p,q} \to C^{p,q+1}$，使得
$$ d_I^2 = 0, \qquad d_{II}^2 = 0, \qquad d_I d_{II} = d_{II} d_I . $$
假设对每个 $n$，只有有限多个满足 $p + q = n$ 的 $C^{p,q}$ 非零。**全复形** $\operatorname{Tot}(C)$ 的项和微分为
$$ \operatorname{Tot}(C)^n = \bigoplus_{p+q=n} C^{p,q}, \qquad D = d_I + (-1)^p d_{II} \ \text{ on } C^{p,q} . $$ {#eq:chcx-total}
:::

::: lean def:chcx-total
:::

第一个下标是水平的，方块可交换。符号使它们变成反交换的方块，因此$D^2 = 0$：从$C^{p,q}$到$C^{p+1,q+1}$的两条路径得到$(-1)^{p+1} d_{II}d_I + (-1)^p d_I d_{II} = 0$。若一条对角线上有无穷多项，就有两种总复形：$\operatorname{Tot}^{\oplus}$用直和，$\operatorname{Tot}^{\Pi}$用积，前提是该范畴有这些可数直和与积。它们的上同调可能不同（@exr:chcx-two-totals）。张量积$A \otimes_R B$是双复形$A^p \otimes_R B^q$的$\operatorname{Tot}^{\oplus}$。@fig:chcx-total展示了对角线。

::: figure fig:chcx-total {fig=a10-chcx-total width=0.95}
一个双复形及其总复形。对角线上的各项$p + q = n$构成$\operatorname{Tot}^n$。在奇数$p$的列中，竖直箭头在总微分中取负号。
:::

::: example ex:chcx-square (整数方阵)
设当$p, q \in \{0, 1\}$时$C^{p,q} = \mathbb{Z}$，否则取$0$，且$d_I = 2$、$d_{II} = 3$。则$\operatorname{Tot}(C)$为
$$ \mathbb{Z} \xrightarrow{\ (2,\, 3)\ } \mathbb{Z}^2 \xrightarrow{\ (u, v) \mapsto -3u + 2v\ } \mathbb{Z} , $$
其中$u$属于$C^{1,0}$，$v$属于$C^{0,1}$。第二个映射的核由$(2, 3)$生成；该映射是满射，因为$2$和$3$互素。因此$\operatorname{Tot}(C)$无环，尽管没有一行或一列正合。若用非零整数$m$和$n$代替$2$和$3$，同样计算给出$H^1 \cong H^2 \cong \mathbb{Z}/\gcd(m, n)$。
:::

::: algorithm alg:chcx-total (矩阵的总复形)
输入：有界自由群双复形，以及$d_I$和$d_{II}$的矩阵。输出：$D$的矩阵。

1. 对每个$n$，按$p$的顺序列出满足$p + q = n$的对$(p, q)$。给每一对分配一个大小为$C^{p,q}$的块。
2. 对于每一个$(p, q)$，将矩阵$d_I$放入从$(p, q)$到$(p + 1, q)$的块中。
3. 把$(-1)^p$乘以$d_{II}$的矩阵，放入从$(p, q)$到$(p, q + 1)$的块中。
:::

```go file=examples/A10/chcx/total.go region=total
for _, s := range at[n] { // the blocks (p, q) with p + q = n
    if t, ok := offset[[2]int{s.p + 1, s.q}]; ok {
        put(d, t, s.offset, 1, c.DI(s.p, s.q))
    }
    if t, ok := offset[[2]int{s.p, s.q + 1}]; ok {
        put(d, t, s.offset, sign(s.p), c.DII(s.p, s.q))
    }
}
```

该包的构建测试了$1000$随机张量积，并在每个测试中验证$D^2 = 0$。

## 正合行

下一个定理包含了本书的大部分比较。它说：无论列怎样，只要行正合就够了。

::: theorem thm:chcx-acyclic-rows (无环行) {lean="none: the statement uses the acyclicity of the total complex of a double complex with acyclic rows, which Mathlib does not have"}
设$C$是阿贝尔范畴中的双复形，且存在$p_0$和$q_0$，使得当$p < p_0$或$q < q_0$时$C^{p,q} = 0$。若每一行$C^{\bullet, q}$正合，则$\operatorname{Tot}(C)$无环。若每一列$C^{p, \bullet}$正合，结论同样成立。
:::

::: proof
@fig:chcx-staircase展示了步骤。设$x\colon X \to \operatorname{Tot}(C)^n$满足$Dx = 0$。记$x^p$为其在$C^{p, n-p}$中的分量。则$Dx$在$C^{p+1, n-p}$中的分量为
$$ d_I x^p + (-1)^{p+1} d_{II} x^{p+1} = 0 . $$ {#eq:chcx-staircase}
只有满足$p_0 \leq p \leq n - q_0$的$p$出现。设$P$是满足$x^p \neq 0$的最大$p$。由@eq:chcx-staircase得$d_I x^P = 0$。该行正合，所以在覆盖后$x^P = d_I y$，其中$y$属于$C^{P-1, n-P}$。接着$x - Dy$又被$D$消灭，对$p \geq P$其分量为$0$，因为$Dy$在列$P$和$P - 1$中的分量分别为$d_I y$和$\pm d_{II} y$。重复此过程。最大列号不断减小，经有限步后不再有分量剩下。因此在覆盖后，$x$是各$y$之和的$D$。由@prop:chcx-exact-covers知$\operatorname{Tot}(C)$正合。

对列的情形，交换$p$和$q$。新的总微分在$C^{p,q}$上为$d_{II} + (-1)^q d_I$，而$C^{p,q}$上的$(-1)^{pq}$是从旧总复形到新总复形的同构。
:::

::: figure fig:chcx-staircase {fig=a10-chcx-staircase width=0.95}
证明中的阶梯，对应$p_0 = q_0 = 0$和$n = 3$。余循环$x$在对角线的每个点上有一个分量。追迹从右下角开始，那里$d_I x^3 = 0$。每个$y$去掉最后一个分量，并改变它前一个分量。
:::

在第一列中，一行的正合性说明$d_I$是单射，那里的最后一个分量正是$0$本身。零的假设是必要的，因为阶梯必须终止（@exr:chcx-two-totals）。

我们把定理转化为一个比较。为此，把一个态射放进一个复形中，当该态射是拟同构时，这个复形正合。

::: lemma lem:chcx-row-cone (把态射看作复形) {lean="none: the proof is long and is left to a later pass"}
设$f\colon A \to B$是阿贝尔范畴中复形间的态射。设$E^i = A^{i+1} \oplus B^i$，其中$d(a, b) = (-da, fa + db)$。则$E$是复形，且$E$无环当且仅当$f$是拟同构。
:::

::: proof
我们用$a$和$b$记从对象$X$出发的态射。首先，$d^2(a, b) = (d^2a, -fda + dfa + d^2b) = 0$。

设$E$无环。若$a$是$A$的余循环，且在覆盖后满足$fa = db$，则$d(a, -b) = 0$，所以在覆盖后$(a, -b) = d(a', b')$，从而$a = d(-a')$。因此$H^i(f)$是单射。若$b$是$B$的余循环，则$d(0, b) = 0$，所以在覆盖后$(0, b) = (-da', fa' + db')$。因此$a'$是余循环，且$b$与$fa'$属同一类。所以$H^i(f)$是满射。

反之，设$f$是拟同构，且$d(a, b) = 0$。则$da = 0$且$fa = d(-b)$。由于$H^{i+1}(f)$是单射，在覆盖后$a = da'$，且$(a, b) + d(a', 0) = (0, b_1)$，其中$b_1 = b + fa'$、$db_1 = 0$。由于$H^i(f)$是满射，在覆盖后$b_1 = fa'' + db''$，其中$da'' = 0$。所以$(0, b_1) = d(a'', b'')$，且$(a, b) = d(a'' - a', b'')$。
:::

第2章把这个复形称为$f$的锥。

::: corollary cor:chcx-rows-qis (行上的拟同构) {lean="none: the proof needs the acyclicity of the total complex of a double complex with acyclic rows, which Mathlib does not have"}
设$f\colon C \to C'$是双复形间的态射，满足@thm:chcx-acyclic-rows中的零点假设。若$f$在每一行上都是拟同构，则$\operatorname{Tot}(f)$是拟同构。对列也同样成立。
:::

::: proof
设$E^{p,q} = C^{p+1,q} \oplus C'^{p,q}$，每行的微分为@lem:chcx-row-cone，两个加项上均为$d_{II}$。方块可交换，因为$f$和$d_I$与$d_{II}$可交换。由引理，$E$的各行正合，所以$\operatorname{Tot}(E)$无环。在$c \in C^{p+1,q}$上，$E$的总微分为
$$ (-d_I c + (-1)^p d_{II} c,\ fc) = (-Dc,\ fc) , $$
因为$D = d_I + (-1)^{p+1} d_{II}$在$C^{p+1,q}$上。所以$\operatorname{Tot}(E)$是@lem:chcx-row-cone关于$\operatorname{Tot}(f)$的复形，且$\operatorname{Tot}(f)$是拟同构。对列的情形，交换$p$和$q$。
:::

## 符号表 {#sec:chcx-signs}

此表汇集了本章的约定。这些约定在全书成立，后续每章各自增添新的约定。

| 对象 | 约定 |
| --- | --- |
| 次数 | $d^i\colon C^i \to C^{i+1}$，链复形中$C^i = C_{-i}$ |
| 移位 | $C[1]^i = C^{i+1}$ 与 $d_{C[1]} = -d_C$；态射移位时不带符号 |
| 同伦 | $f - g = ds + sd$ 与 $s^i\colon A^i \to B^{i-1}$ |
| Hom 复形 | $d(f) = d_B f - (-1)^n f d_A$，其中$f$的次数为$n$，且$H^n = \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(A, B[n])$ |
| 张量积 | $d(a \otimes b) = da \otimes b + (-1)^i a \otimes db$ 对于 $a \in A^i$ |
| 两者兼有 | $\operatorname{Hom}^\bullet(A, B[1])$ 与 $A[1] \otimes B$ 无符号；对$\operatorname{Hom}^\bullet(A[1], B)$，在$n$中的符号为 $(-1)^n$，对$A \otimes B[1]$，在$A^i$上的符号为 $(-1)^i$（@prop:chcx-shift-signs） |
| 伴随 | $f(a \otimes b)$ 无符号；形式 A6 中带符号 $(-1)^{\lvert m \rvert \lvert y \rvert}$ |
| 双复形 | 方块可交换，且 $D = d_I + (-1)^p d_{II}$ |
| 连接态射 | $\delta x p = \pi w$ 在 @eq:chcx-snake-rule 中，无符号 |

其他书籍有所不同，因此抄写公式前先作比较。A6 和 G5 用下标写链复形，而$H_i = H^{-i}$把两者对应起来。Mathlib 的移位、同伦、Hom 复形和总复形与本书相同。Weibel [@weibel1994] 要求双复形的方块反交换，其移位方向相反。对链复形，其规则为$C[p]_n = C_{n+p}$，经@eq:chcx-index变为$C[p]^n = C^{n-p}$。因此本书的$C[1]$即其$C[-1]$。

::: check chk:chcx-double
1. 在@ex:chcx-square中，从$C^{1,0}$和$C^{0,1}$出发的两个映射，哪一个带符号？
2. 设$C$是只含两行$q = 0$和$q = 1$的双复形，两行都正合且有下界。为什么$\operatorname{Tot}(C)$无环？它的各项是什么？
3. 设$C$满足零点假设，设$H$是双复形，其中当$p \neq 0$或$H^{0,q} = \ker(C^{0,q} \to C^{1,q})$时$H^{p,q} = 0$。假定当$p < 0$时$C^{p,q} = 0$，且各行在每个$p > 0$处正合。比较$\operatorname{Tot}(H)$和$\operatorname{Tot}(C)$。
:::

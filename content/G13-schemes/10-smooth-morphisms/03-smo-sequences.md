---
title: 两个精确序列
---

## 序列

环的链$A \to B \to C$给出三个微分模。它们之间有什么关系？下面的第一个序列是链式法则。第二个描述一个闭子概形。

::: theorem thm:smo-sequences (两个精确序列) {lean="none: this library has only the first exact sequence"}
设$A \to B \to C$为环的同态。

1. $C$-模的序列
$$ C \otimes_B \Omega_{B/A} \xrightarrow{\ \alpha\ } \Omega_{C/A} \to \Omega_{C/B} \to 0, \qquad \alpha(c \otimes db) = c\,db , $$ {#eq:smo-first}
是正合的。映射$\alpha$是单射，且其像是直和因子，当且仅当对每个$C$-模$M$，每个$A$-导数$B \to M$都能延拓为$A$-导数$C \to M$。
2. 设 $C = B/J$。则 $\Omega_{C/B} = 0$，且 $C$-模序列
$$ J/J^2 \xrightarrow{\ \beta\ } C \otimes_B \Omega_{B/A} \xrightarrow{\ \alpha\ } \Omega_{C/A} \to 0, \qquad \beta(b) = 1 \otimes db , $$ {#eq:smo-second}
是正合的。映射$\beta$是单射，且其像是直和因子，当且仅当存在$A$-代数同态$s : C \to B/J^2$，使它与$B/J^2 \to C$的复合是恒等映射。
:::

::: proof
*第一部分。* $\Omega_{C/B}$的生成元与关系是$\Omega_{C/A}$的生成元与关系，再加上对$b \in B$而言的关系$db = 0$。因此$\Omega_{C/B}$是$\Omega_{C/A}$除以由$db$生成的子模所得的商，而这个商正是$\alpha$的像。

线性映射$C \otimes_B \Omega_{B/A} \to M$是$A$-导数$B \to M$，线性映射$\Omega_{C/A} \to M$是$A$-导数$C \to M$。与$\alpha$的复合给出该导数的限止。若$\alpha$有线性映射$\rho$满足$\rho\alpha = 1$，则$C \otimes_B \Omega_{B/A}$上的每个线性映射$u$都是$(u\rho)\alpha$，因此每个导数都能延拓。反之，设$M = C \otimes_B \Omega_{B/A}$，并延拓导数$b \mapsto 1 \otimes db$。这个延拓是$\Omega_{C/A}$上的线性映射$\rho$，满足$\rho\alpha = 1$。

*第二部分，正合性。* 有$\Omega_{C/B} = 0$，因为对所有$b \in B$都有$d\bar{b} = 0$。对$b, b' \in J$，元素$1 \otimes d(bb') = \bar{b} \otimes db' + \bar{b}' \otimes db$是$0$。对$c \in B$和$b \in J$，有$1 \otimes d(cb) = \bar{c} \otimes db$。因此$\beta$定义良好且是线性的，并且$\alpha\beta = 0$。设$Q$是$\beta$的余核。导数$B \to Q$（$b \mapsto 1 \otimes db$）在$J$上是$0$，因此它给出导数$C \to Q$和线性映射$\Omega_{C/A} \to Q$。这个映射是$Q \to \Omega_{C/A}$的逆，因为两者都把$db$的类保持不变。

*第二部分，分裂。* 设给定$s$。令对$b \in B$有$D(b) = b - s(\bar{b}) \in J/J^2$。在环$B/J^2$中，有
$$ D(bb') = bb' - s(\bar{b})s(\bar{b}') = b\,D(b') + s(\bar{b}')\,D(b) = \bar{b}\,D(b') + \bar{b}'D(b) . $$
因此$D$是$A$-导数$B \to J/J^2$，且对$b \in J$有$D(b) = b$。它给出$C \otimes_B \Omega_{B/A}$上的线性映射$\rho$，满足$\rho\beta = 1$。反之，设$\rho\beta = 1$，并令$D(b) = \rho(1 \otimes db)$。从$B$到$B/J^2$的映射$b \mapsto b - D(b)$是$A$-代数同态，因为乘积$D(b)D(b')$为$0$。它在$J$上是$0$，因此给出$s$。
:::

::: example ex:smo-not-injective (左端的映射可能有核)
*第一个序列。* 设$k$为任意域，且$B = k[t^2, t^3] \subset C = k[t]$。记$x = t^2$、$y = t^3$，则环$B$是尖点$y^2 = x^3$。由@ex:smo-node-cusp，模$C \otimes_B \Omega_{B/k}$的生成元为$dx$、$dy$，且唯一的关系是$t^3(2\,dy - 3t\,dx) = 0$。元素$\omega = 3t\,dx - 2\,dy$不是该关系的倍数，因为$t^3$不是单位。所以$\omega \neq 0$。但$\alpha(\omega) = 3t \cdot 2t\,dt - 2 \cdot 3t^2dt = 0$在$\Omega_{C/k}$中。

*第二个序列。* 设$C = k[x]/(x^2)$，令$J = (x^2) \subset B = k[x]$。则$J/J^2$是$C$上的自由模，基为$x^2$，且$\beta(x^2) = 2x\,dx$。因此$x^3$的类不是$0$，而是$\beta(x^3) = 2x^2dx = 0$。
:::

第一类核在尖点本身上就能看到。在$\Omega_{B/k}$中考虑
$$ \omega = 3y\,dx - 2x\,dy, \qquad y\,\omega = 3x^3dx - x(2y\,dy) = 3x^3dx - 3x^3dx = 0 . $$ {#eq:smo-torsion}
不过仍有$\omega \neq 0$。否则，对某个$c \in B$有$(3y, -2x) = c\,(-3x^2, 2y)$。在$k(t)$中这给出$c = -1/t$：若$2 \neq 0$在$k$中，则由第二个分量得到；若$2 = 0$，则由第一个分量得到。但$-1/t \notin B$。所以$\Omega_{B/k}$有一个挠元素，尽管$B$是整环。映到$k(t) \otimes \Omega_{B/k}$的映射把它消掉了。

## 局部化与基变换

::: proposition prop:smo-base-change (局部化与基变换) {lean="none: this library has the base change in part 3, but not the localizations in parts 1 and 2"}
设$A \to B$是环同态。

1. 设$T$是$B$的乘法子集。则$T^{-1}\Omega_{B/A} \to \Omega_{T^{-1}B/A}$是同构。
2. 设$A \to A_1$是$A$的局部化，且$A \to B$经由它分解。则$\Omega_{B/A} = \Omega_{B/A_1}$。
3. 设$A \to A'$为任意同态，且$B' = A' \otimes_A B$。则$A' \otimes_A \Omega_{B/A} \to \Omega_{B'/A'}$、$a' \otimes db \mapsto a'\,d(1 \otimes b)$是同构。
:::

::: proof
1. 设$C = T^{-1}B$，设$M$是$C$-模，$D : B \to M$是$A$-导数。同态$B \to C \oplus M$$b \mapsto (b, D(b))$将每个$t \in T$映射为单位，因为$(t, m)$的逆是$(t^{-1}, -t^{-2}m)$。因此它以唯一方式延拓到$C$，且$D$也以唯一方式延拓为$C$的导数。由@thm:smo-sequences知，$\alpha$是单射。其余核$\Omega_{C/B}$是$0$，因为在其中包含$0 = d(t \cdot t^{-1}) = t\,d(t^{-1})$。
2. 设$a \in A$在$A_1$中成为单位。则在$\Omega_{B/A}$中有$0 = d(a \cdot a^{-1}) = a\,d(a^{-1})$。所以在$A_1$的像上，$d$已经是$0$。
3. $B$在$A$上的表示，就是$B'$在$A'$上的表示，且雅可比矩阵相同。应用@prop:smo-jacobian。
:::

第三部分说明：$\Omega$的纤维可以在映射的纤维上计算。对$\mathbb{Z}[i]$和$A' = \mathbb{F}_p$，当$p$为奇数时得到$\Omega = 0$。对$p = 2$，得到$\mathbb{F}_2[x]/(x^2 + 1)$，这是秩为$1$的自由模，作用在自身上。

::: check chk:smo-sequences
1. 计算$\mathbb{Z} \to \mathbb{Z}[x] \to \mathbb{Z}[x, y]$的序列@eq:smo-first。它分裂吗？
2. 计算$A = k$、$B = k[x]$和$J = (x)$的@eq:smo-second。给出一个映射$s$。
3. 设$p$为质数。证明$\mathbb{Z}/p^2 \to \mathbb{F}_p$没有截面$s$。$\beta$对于$A = B = \mathbb{Z}$和$J = (p)$是什么？
4. 设 $B = k[x]/(x^n)$ 与 $n \ge 1$。对于 $k$ 的哪些性质，使得 $\Omega_{B/k}$ 在 $B$ 上的秩为 $1$？
:::

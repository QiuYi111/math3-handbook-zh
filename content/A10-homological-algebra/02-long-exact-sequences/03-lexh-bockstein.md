---
title: Bockstein 序列
---

## 模 n 的上同调

设$C$为一个由无挠阿贝尔群构成的复形，且$n \geq 1$。乘以$n$是复形间的态射$C \to C$，且为单态射，因为没有$C^i$含有阶整除$n$的元素，除了$0$。所以
$$ 0 \to C \xrightarrow{\ n\ } C \to C/nC \to 0 $$ {#eq:lexh-n}
是一个复流形的短正合序列。对于阿贝尔群$M$，我们用${}_nM = \{x \in M : nx = 0\}$表示其*$n$- torsion*。

::: proposition prop:lexh-bockstein (Bockstein 序列) {lean="none: the proof is long and is left to a later pass"}
设$C$是自由阿贝尔群的复流形，且$n \geq 1$。

1. 每一个$i$都对应一个自然的短正合序列
$$ 0 \to H^i(C)/nH^i(C) \to H^i(C/nC) \xrightarrow{\ \delta\ } {}_nH^{i+1}(C) \to 0 . $$ {#eq:lexh-bockstein}
如果$c \in C^i$满足$dc = na$，则$\delta$将$c$的类映射到$a$的类。
2. 设$\beta\colon H^i(C/nC) \to H^{i+1}(C/nC)$为$\delta$接上模$n$的约简。则$\beta^2 = 0$。
3. $\beta$是短正合序列$0 \to C/nC \xrightarrow{n} C/n^2C \to C/nC \to 0$的连接态射。
:::

::: proof
第一部分取@eq:lexh-n的长正合序列。$n$在$H^i(C)$上诱导的态射是乘法$n$，因为$H^i$是加性的。其余项是$H^i(C)/nH^i(C)$，在其作用下$H^{i+1}(C)$的核是${}_nH^{i+1}(C)$。在它们之间的三个项上的正合性给出@eq:lexh-bockstein。该公式是@prop:lexh-delta-formula，其中提升为$b = c$。复流形$C \to D$的 torsion-free 组间的态射给出序列@eq:lexh-n的态射，因此@prop:lexh-natural具有自然性。

第二部分中，令$\rho\colon H^i(C) \to H^i(C/nC)$为每一次数的约化。则$\beta^2 = \rho\,(\delta\rho)\,\delta$，且$\delta\rho = 0$，因为长序列是精确的。

第3部分中，乘以$n$在$C/nC$到$C/n^2C$之间是良定义且单射的，因为$C$是无挠的。还原$C \to C/nC$和$C \to C/n^2C$以及$C/nC$的恒等式构成从@eq:lexh-n到新序列的态射。由@prop:lexh-natural可知，新的连通态射是$\rho\delta = \beta$。
:::

映射$\beta$是**博克斯坦同态**。由第3部分可知，只需复形$C/n^2C$。

## 开场问题

对于一个链复形，@eq:lexh-bockstein中的 torsion 与 $H_{i-1}(C)$ 中的相同。取 $n = 2$ 和 @eq:lexh-opening 的同调 $\mathbb{Z}, \mathbb{Z}/2, 0$。商群 $H_i/2H_i$ 的维数为 $1, 1, 0$，且在相同次数 $i = 0, 1, 2$ 中的 torsion 群 ${}_2H_{i-1}$ 的维数为 $0, 0, 1$。因此，$C/2C$ 的同调的维数为 $1, 1, 1$，对于每一个具有这种同调的 torsion-free 组的复形。

一般来说，设$C$的上同调是有限生成的。$H^i(C)$的一个子项$\mathbb{Z}$在$H^i(C/nC)$中给出$\mathbb{Z}/n$。一个子项$\mathbb{Z}/m$在两个次数中给出$\mathbb{Z}/\gcd(m, n)$：在$H^i(C/nC)$中作为商，以及在$H^{i-1}(C/nC)$中作为挠部分。第五章表明，当$C^i$是自由的时，@eq:lexh-bockstein会分裂，但没有自然的选择方式来确定这个分裂。

## 兰兰看到的是博克斯坦同态所察觉的内容。

::: example ex:lexh-four (一个四阶类)
设$C$在$\mathbb{Z} \xrightarrow{4} \mathbb{Z}$的度数$0$和$1$中，且设$n = 2$。则$H^0(C) = 0$和$H^1(C) = \mathbb{Z}/4$。复数$C/2C$是$\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2$，所以$H^0(C/2C) = H^1(C/2C) = \mathbb{Z}/2$，与@eq:lexh-bockstein一致。

设$c = 1$是$C^0$的生成元。则$dc = 4 = 2 \cdot 2$，因此$\delta[c]$是$2$在$\mathbb{Z}/4$中的类。它不是$0$。但其对$2$的约化为$0$，所以$\beta = 0$。
:::

对于$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$相同的计算得到$dc = 2 \cdot 1$，且$\beta$是同构。@fig:lexh-bockstein比较了两者。

::: figure fig:lexh-bockstein {fig=a10-lexh-bockstein width=0.95}
模 $2$ 循环群的两个迹。左图：$H^1(C) = \mathbb{Z}/2$ 时，态射 $\beta$ 连接这两个迹。右图：$H^1(C) = \mathbb{Z}/4$ 时，下类映到 $\mathbb{Z}/4$ 中的 $2$，其约化为 $0$，而 $\beta$ 看不到这一对。
:::

一般来说，设 $p$ 为素数，$H^{i+1}(C)$ 是有限生成的。$\beta$ 在 $H^i(C/pC)$ 上的秩，是 $H^{i+1}(C)$ 分解为素数幂或无限阶循环群时 $\mathbb{Z}/p$ 的个数。每个这样的项 $\mathbb{Z}/p^k$ 恰有一个阶为 $p$ 的元素（不计倍数），即 $p^{k-1}$。它对 $p$ 的约化不等于 $0$，当且仅当 $k = 1$。具有 $k = 2$ 的项还需要第二种运算，作用于 $\beta$ 的上同调（@exr:lexh-couple）。第八章把它变成一个谱序列。

::: check chk:lexh-bockstein
1. 设 $H^i(C) = \mathbb{Z}/6$ 在 $i = 3$ 时成立，否则为 $0$，其中 $C$ 是无挠群构成的复形。求群 $H^i(C/4C)$ 的阶。
2. 为什么 @prop:lexh-bockstein 需要 $C^i$ 是无挠的？在次数 $0$ 用 $n = 2$ 检验 $C = \mathbb{Z}/2$。
3. 在 @ex:lexh-four 中，对于 $n = 4$，$\delta$ 和 $\beta$ 分别是什么？
:::

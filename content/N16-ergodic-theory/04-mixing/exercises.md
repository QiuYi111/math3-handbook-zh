---
title: 练习
---

::: exercise exr:wmx-doubling {level=1}
计算二倍映射$T$、$A = [0, \frac12)$以及每个$n \ge 0$的$m(A \cap T^{-n}A)$。
:::

::: exercise exr:wmx-rotation-sets {level=1}
设$\alpha$为无理数。列举两个集合$A, B$，直接说明$R_\alpha$不具备混合性。
:::

::: exercise exr:wmx-order-four {level=1}
矩阵行向量为$(0, -1)$和$(1, 0)$的环面映射是否是遍历的？如果不是，请找出一个不变函数。
:::

::: exercise exr:wmx-three-states {level=1}
找出一个具有三个状态的马尔可夫移位，该移位是遍历的但不是混合的。
:::

::: exercise exr:wmx-factor {level=2}
证明：混合系统的因子也是混合的。
:::

::: exercise exr:wmx-power-mixing {level=2}
设$T$是混合的。证明对每个$k \ge 1$，$T^k$都是混合的。
:::

::: exercise exr:wmx-power-weak {level=2}
设$k \ge 1$。证明$T$弱混合当且仅当$T^k$弱混合。“遍历”是否也有同样的结论？
:::

::: exercise exr:wmx-dense-family {level=2}
证明 @prop:wmx-dense-family。
:::

::: exercise exr:wmx-simple {level=2}
设$T$是遍历的。证明@prop:wmx-eigenvalue-group的第1和第2部分。
:::

::: exercise exr:wmx-rotation-test {level=3}
设$T$是遍历的。证明$T$弱混合当且仅当：对圆上的每个遍历旋转$S$以及$\{0, \dots, q - 1\}$上每个满足$q \ge 1$的循环系统$S : y \mapsto y + 1$，$T \times S$都是遍历的。
:::

::: exercise exr:wmx-doubling-orders {level=3}
证明：二倍映射以及每一个伯努利移位对每个$k \ge 2$都是$k$混合的。
:::

::: exercise exr:wmx-blum-hanson {level=3 source=blumhanson1960}
设$T$为混合的，设$n_1 < n_2 < \cdots$为非负整数且$f \in L^2$。证明$\frac1N \sum_{i=1}^{N} f \circ T^{n_i} \to \int f \, d\mu$在$L^2$中。
:::

::: exercise exr:wmx-isometry {level=3}
设$T$是紧度量空间$X$的一个等距变换。设Borel概率测度$\mu$关于$T$是遍历的，并且在每个非空开集上为正。证明：除非$X$是一个点，否则$T$不是弱混的。
:::

::: exercise exr:wmx-chacon-measure {level=3}
1. 证明$h_n$在@eq:wmx-heights中的公式，并证明查康映射所有间隔段的总测度等于第一座塔测度的一半。
2. 从长度为$1$的区间开始，每一步将其切成三列，在第$n = 0, 1, 2, \dots$步于中间列放置$s_n \ge 0$个间隔段。哪些序列使整个空间具有有限测度？如果间隔段的数量等于塔的高度，会怎样？
:::

::: exercise exr:wmx-halmos {level=4 source=halmos1944}
设$G$是保持$m$的$[0, 1)$的可逆映射构成的空间，配备@sec:wmx-generic的弱拓扑。

1. 证明：弱混合映射是可数个开集的交。
2. 证明它们稠密。提示：用二进区间的一个置换逼近映射，让该置换为一个循环，再利用查康映射的罗赫林塔。
:::

::: exercise exr:wmx-chacon-centralizer {level=4 source=deljunco1978}
设$T$为查康映射，$S$是$[0, 1)$上保持$m$的映射，且几乎处处有$ST = TS$。证明几乎处处有$S = T^k$，其中$k \in \mathbb{Z}$为某个整数。提示：让$x$穿过塔$n$三次，并比较$Sx$在这些时刻读到的$0$和$1$的三个词。
:::

::: exercise exr:wmx-chacon-compute {level=2 compute=true}
对查康映射和$B = [0, \frac23)$，用精确整数计算所有$n \le 2000$下的$m(B \cap T^{-n}B)$。将高度处的值与@eq:wmx-peaks比较。有多少个$n$到$\frac49$的距离大于$\frac{1}{20}$？这些$n$在哪里？
:::

::: exercise exr:wmx-lean {level=2 lean=true}
用 Lean 与 Mathlib 证明：若$T$保持概率测度$\mu$，且$T \times T$关于$\mu \times \mu$是遍历的，则$T$是遍历的。
:::

## 谈谈它

一部影片显示，机器正在搅拌杯中的牛奶。一小时后，到处都有细小的白色丝线，但在显微镜下，牛奶仍与咖啡分离。这是本章所说的混合吗？勺子的大小与它有什么关系？

---
title: QR 算法
---

前面的方法每次只求一个特征值。求全部特征值时，我们同时迭代整个基底，并保持基底正交归一，使各列不会都转向$v_1$。把这一想法安排好，就是@alg:nla-qr的 QR 算法。本节说明它为什么有效，以及它的移位为什么让它很快。

## 同时迭代

::: definition def:evc-simultaneous (同步迭代)
设$A$为$n \times n$矩阵，$\hat Q_0$为$n \times p$矩阵且列正交归一。**同步迭代**对$k = 1, 2, \dots$计算：
$$ Z_k = A \hat Q_{k - 1} , \qquad Z_k = \hat Q_k \hat R_k , $$
其中$\hat Q_k \hat R_k$是$Z_k$的 QR 分解，$\hat R_k$的对角元取正。
:::

::: lean def:evc-simultaneous
:::

$\hat Q_k$列使用幂方法。$i$列的跨度是$A^k$作用在$\hat Q_0$的前$i$列的跨度上的结果，而QR分解仅选取其一个正交归一基。当达到$\lvert \lambda_i \rvert > \lvert \lambda_{i + 1} \rvert$时，该跨度以速率$\lvert \lambda_{i + 1} / \lambda_i \rvert$收敛到$v_1, \dots, v_i$的不变子空间 [@golubvanloan2013, 第7.3节]。因此，$\hat Q_k$的第$i$列，与前$i - 1$列正交，会趋向于该子空间中与$v_1, \dots, v_{i - 1}$正交的方向。

例：对于一个实对称矩阵$A$，这些方向就是特征向量$v_1, \dots, v_n$本身，且$\hat Q_k^{\mathsf T} A \hat Q_k$趋近于对角矩阵，该矩阵的对角线元素为特征值。

反例：若$A$是平面绕某点的旋转，由$90°$决定，则$\lvert \lambda_1 \rvert = \lvert \lambda_2 \rvert = 1$成立，且$\hat Q_k$的第一列在每一步都按$90°$旋转，却不收敛。

## QR算法是同时迭代法。

未移动的QR算法设定 $A_0 = A$，对于 $k \ge 1$，分解出 $A_{k - 1} = Q_k R_k$，并以相反顺序相乘因子：

```go file=examples/C1/eigen/eigen.go region=qr-unshifted
q, r := QR(a)       // A_k = Q_{k+1} R_{k+1}
a = Mul(r, q)       // A_{k+1} = R_{k+1} Q_{k+1} = Q_{k+1}^T A_k Q_{k+1}
Qbar = Mul(Qbar, q) // the product Q_1 ... Q_{k+1}
```

::: theorem thm:evc-qr-simultaneous (QR 与同时迭代)
设$A$可逆，取$R_k$中对角线为正的QR分解，令$\bar Q_k = Q_1 Q_2 \cdots Q_k$和$\bar R_k = R_k \cdots R_2 R_1$。则
$$ A^{k} = \bar Q_k \bar R_k , \qquad A_k = \bar Q_k^{\mathsf T} A \bar Q_k . $$ {#eq:evc-qr-power}
因此 $\bar Q_k$等于同时迭代的矩阵 $\hat Q_k$，使用 $p = n$和 $\hat Q_0 = I$。
:::

::: proof
由于 $R_k = Q_k^{\mathsf T} A_{k - 1}$，我们得到 $A_k = R_k Q_k = Q_k^{\mathsf T} A_{k - 1} Q_k$，归纳法得出 $A_k = \bar Q_k^{\mathsf T} A \bar Q_k$。对于幂的情况，情形 $k = 1$ 是 $A = Q_1 R_1$。如果 $A^{k - 1} = \bar Q_{k - 1} \bar R_{k - 1}$，那么
$$ A^{k} = A \bar Q_{k - 1} \bar R_{k - 1} = \bar Q_{k - 1} A_{k - 1} \bar R_{k - 1} = \bar Q_{k - 1} Q_k R_k \bar R_{k - 1} = \bar Q_k \bar R_k , $$
第二步使用了$A \bar Q_{k - 1} = \bar Q_{k - 1} A_{k - 1}$。对于最后的结论，假设$\hat Q_{k - 1} = \bar Q_{k - 1}$。则得到$Z_k = A \bar Q_{k - 1} = \bar Q_{k - 1} A_{k - 1} = \bar Q_k R_k$，这是一个对角线元素为正的QR分解。由于$Z_k$可逆，该分解是唯一的，因此$\hat Q_k = \bar Q_k$。
:::

::: lean thm:evc-qr-simultaneous
:::

$A_k$ 的 $(i, j)$ 项等于 $q_i^{\mathsf T} A q_j$ 的 $q_i$ 列的 $\bar Q_k$ 项。对于一个具有 $\lvert \lambda_1 \rvert > \dots > \lvert \lambda_n \rvert$ 的对称矩阵 $A$，非对角元素趋于 0，次对角元素 $(j + 1, j)$ 每步大约减少 $\lvert \lambda_{j + 1} / \lambda_j \rvert$ [@trefethenbau1997，第 28 讲]。QR 算法无需显式计算 $A^k$，正交因子使其保持向后稳定。A2 首先将 $A$ 化为 Hessenberg 形式（@thm:nla-hessenberg），因为 QR 步保持该形式且仅需 $O(n^{2})$ 次浮点运算（@thm:nla-qr-step）；对称矩阵变为三对角矩阵，每步需 $O(n)$ 次浮点运算。

@fig:evc-qr (a) 在 @fig:evc-rqi 的三对角矩阵 $B$ 上运行 40 步未移位运算。四个次对角线元素分别按比例 $0.73$、$0.71$、$0.60$ 和 $0.14$ 减小。只有最后一个在合理时间内收敛。

## 降阶与移位

当$h_{n, n - 1}$小于单位舍入误差乘以$\lvert h_{n - 1, n - 1} \rvert + \lvert h_{nn} \rvert$时，我们把它设为0。此时矩阵变成块三角矩阵，$h_{nn}$是$H$中某个子矩阵的特征值，误差在该数量级内，迭代在主对角线的$(n - 1) \times (n - 1)$块上继续进行。这一步称为**降阶**。如果其他某个次对角线元素变得可以忽略，问题就以同样的方式分裂成两个更小的问题。

最后一行收敛最快，加上一个移位后收敛速度更快。一步操作包含移位$s$，分解$A_{k - 1} - sI = Q_k R_k$，并设定$A_k = R_k Q_k + sI$。通过将@thm:evc-qr-simultaneous应用于$A - sI$，矩阵$\bar Q_k$的最后一列进行带有移位$s$（@exr:nla-qr-power）的逆迭代，因此$h_{n, n - 1}$减少为$\lvert \lambda_n - s \rvert / \lvert \lambda_{n - 1} - s \rvert$倍的@prop:evc-inverse-rate。当使用$s = h_{nn}$，即最后一列的雷利商时，这就是雷利商迭代法，对于对称矩阵，其收敛阶为三次。但有一种情况会使其失效。

::: example ex:evc-qr-stall
取$A = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$，其特征值为$1$和$-1$。雷利移位为$h_{22} = 0$。QR分解为$A = A \cdot I$，因此$RQ = A$，迭代不再移动。向量$e_2$的雷利商为0，恰好位于两个特征值正中间，从该向量出发的反迭代无法做出选择。
:::

::: definition def:evc-wilkinson-shift (威尔金森移位)
设$H$的末尾$2 \times 2$块为$\begin{pmatrix} a & b \\ c & d \end{pmatrix}$。**威尔金森移位**是这个块中更靠近$d$的特征值。对于对称块（$c = b$），它为
$$ s = d - \frac{\operatorname{sign}(\delta) \, b^{2}}{\lvert \delta \rvert + \sqrt{\delta^{2} + b^{2}}} , \qquad \delta = \frac{a - d}{2} , $$ {#eq:evc-wilkinson-shift}
其中$\operatorname{sign}(0) = 1$。
:::

::: lean def:evc-wilkinson-shift
:::

在@ex:evc-qr-stall中，块就是整个矩阵，威尔金森移位是一个精确的特征值，因此一步即可降阶。一般情况下，接近收敛时该移位和雷利移位一样好，因为此时$b$很小，且$s - d = O(b^{2})$。远离收敛时，它利用了矩阵中更多的信息。威尔金森证明，对对称三对角矩阵，使用这种移位的QR算法总是收敛的[@wilkinson1968]；实际应用中，每求出一个特征值需要两到三步。带降阶检验的`Eig`移位循环为：

```go file=examples/C1/eigen/eigen.go region=qr-shifted
if cmplx.Abs(h[n-1][n-2]) <= eps*(cmplx.Abs(h[n-1][n-1])+cmplx.Abs(h[n-2][n-2])) {
    eig = append(eig, h[n-1][n-1]) // deflation: h_nn is an eigenvalue
    n, since = n-1, 0
    continue
}
s := Wilkinson(h[n-2][n-2], h[n-2][n-1], h[n-1][n-2], h[n-1][n-1])
if since > 0 && since%10 == 0 { // an exceptional shift breaks a rare cycle
    s = h[n-1][n-1] + complex(0.75*cmplx.Abs(h[n-1][n-2]), 0.5*cmplx.Abs(h[n-1][n-2]))
}
qrStep(h, n, s) // the leading n by n block becomes RQ + sI
steps, since = steps+1, since+1
```

@fig:evc-qr(b) 在$B$上运行这一算法。每个次对角线元素都要等到它成为活跃块的最后一个元素，然后在两到三步内降到$10^{-12}$以下。五个特征值整个过程共需9步。

::: figure fig:evc-qr {fig=c1-evc-qr width=0.95}
三对角矩阵$B$的QR迭代结果的次对角线元素$\lvert h_{j + 1, j} \rvert$。(a) 不移位时，它们分别按速率$\lambda_{j + 1} / \lambda_j$衰减；加粗的线是$j = 4$，速率为$0.14$。(b) 使用威尔金森移位和降阶，五个特征值在9步内全部求出。
:::

实非对称矩阵可能有复特征值，此时威尔金森移位也是复数。`Eig`在复数运算下工作。弗朗西斯把移位为$s$和$\bar s$的两步合并为一步，在实数运算中进行，并隐式地作用于赫森伯格矩阵[@francis1962]。这种双重移位是LAPACK方法的基础（@exr:nla-francis）。用它求稠密$n \times n$矩阵的全部特征值约需$10 n^{3}$次浮点运算，特征向量则另外约需$15 n^{3}$次[@golubvanloan2013，第7.5节]。

::: pitfall pit:evc-no-hessenberg
不要直接对完整矩阵执行QR步骤。否则每步需要$O(n^{3})$次浮点运算，而在赫森伯格形式上每步只需$O(n^{2})$次；化为赫森伯格形式的代价，大约相当于一两步这样的运算。
:::

::: check chk:evc-qr
1. 证明：对一个不移位的QR步骤，$A_k = Q_k^{\mathsf T} A_{k - 1} Q_k$。
2. 对称矩阵$A$的特征值是$8, 4, 2, 1$。在不进行位移的情况下，每个次对角线元素以什么速率衰减？
3. 计算块 $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$的威尔金森移位。
:::

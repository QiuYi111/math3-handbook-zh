---
title: 伪谱
---

@sec:ept-opening要求出$A + E$在扰动$E$较小时所有可能的特征值组成的集合。这个集合就是伪谱。

## 三个定义

矩阵$(z I - A)^{-1}$是$A$在$z$处的预解式。在特征值处取$\lVert (z I - A)^{-1} \rVert = \infty$。

::: definition def:ept-pseudospectrum (伪谱)
设 $\varepsilon > 0$。**伪谱** $\Lambda_\varepsilon(A)$，或 $\varepsilon$-伪谱，是满足 $\lVert (z I - A)^{-1} \rVert > 1 / \varepsilon$的所有 $z \in \mathbb{C}$的集合。
:::

::: theorem thm:ept-pseudospectra (三个等价的定义)
对于$\varepsilon > 0$下列集合相等：

1. $\Lambda_\varepsilon(A) = \{ z : \lVert (z I - A)^{-1} \rVert > 1 / \varepsilon \}$;
2. $\{ z : \sigma_{\min}(z I - A) < \varepsilon \}$;
3. $\{ z : z \text{ is an eigenvalue of } A + E \text{ for some } E \text{ with } \lVert E \rVert < \varepsilon \}$.
:::

::: proof
前两个集合相等，因为$\lVert M^{-1} \rVert = 1 / \sigma_{\min}(M)$。

如果$(A + E) v = z v$且$\lVert v \rVert = 1$，那么$\sigma_{\min}(z I - A) \le \lVert (z I - A) v \rVert = \lVert E v \rVert < \varepsilon$。

反过来，设$\sigma = \sigma_{\min}(z I - A) < \varepsilon$且$(z I - A) v = \sigma u$，其中$u$和$v$都是单位向量。那么$E = \sigma u v^{*}$的范数是$\sigma$，并且$(A + E) v = A v + (z I - A) v = z v$。
:::

$z I - A$的最小奇异三元组给出使$z$成为特征值的最小扰动，且这个扰动是秩1的。这些集合都是开集，每个连通分支都包含一个特征值（@exr:ept-pseudospectra-components）。

::: proposition prop:ept-normal-pseudospectra (正规矩阵的伪谱)
对于每一个$A$，$\Lambda_\varepsilon(A)$包含以特征值为中心、半径为$\varepsilon$的开圆盘的并集。如果$A$是正规矩阵，则等于这个并集。如果$A = V \Lambda V^{-1}$成立，则它位于以特征值为中心、半径为$\varepsilon \kappa(V)$的圆盘的并集中。
:::

::: proof
如果$\lvert z - \lambda_i \rvert < \varepsilon$，那么$z$是$A + (z - \lambda_i) I$的特征值，因此第三种定义适用。如果$A = U \Lambda U^{*}$且$U$是酉矩阵，那么$\lVert (z I - A)^{-1} \rVert = \lVert (z I - \Lambda)^{-1} \rVert = 1 / \min_i \lvert z - \lambda_i \rvert$，并且它超过$1 / \varepsilon$当且仅当$z$位于上述某个圆盘内。最后一个结论是将Bauer-Fike定理@eq:ept-bauer-fike应用于第三种定义得到的。
:::

对非正规矩阵，伪谱可能远大于这些圆盘。

## 若尔当块与Grcar矩阵

阶数为$n$的若尔当块$J$的伪谱是以0为圆心的圆盘。对酉矩阵$D = \operatorname{diag}(1, e^{i \varphi}, \dots, e^{i (n - 1) \varphi})$，有$D J D^{-1} = e^{-i \varphi} J$，所以$\sigma_{\min}(z I - J)$只依赖于$\lvert z \rvert$。由@eq:ept-corner的角扰动可知，半径至少为$\varepsilon^{1/n}$。

在@fig:ept-pseudospectra-jordan中，每个半径略高于$\varepsilon^{1/16}$，即$0.750$，$0.562$，$0.422$和$0.316$。对于$\varepsilon = 10^{-16}$，半径是$0.10006$。这是@sec:ept-opening的圆盘：一个后向稳定的算法可以返回其中任意一点。

::: figure fig:ept-pseudospectra-jordan {fig=c3-ept-pseudospectra-jordan width=0.75}
兰兰计算了16阶若尔当块的$\Lambda_\varepsilon(J)$的边界；对$\varepsilon = 10^{-2}$、$10^{-4}$、$10^{-6}$和$10^{-8}$，从外到内，边界分别是半径为$0.799$、$0.577$、$0.427$和$0.318$的圆。这些边界由二分法求得，并在$61 \times 61$个点的网格上与等值线作了核对。半径为$0.1$的虚线圆是$\varepsilon = 10^{-16}$的边界。
:::

阶数为$N$的Grcar矩阵$G$在主对角线下方为$-1$，在主对角线以及上方三条对角线上为1。对$N = 32$，其特征值的实部在$[0.08, 1.66]$内，虚部的模不超过$2.25$。

在@fig:ept-pseudospectra-grcar中，$\varepsilon = 10^{-1}$对应的集合沿虚轴向上延伸到$2.9$，远高于特征值，但不包含0，因为$\sigma_{\min}(G) = 0.95$。$\varepsilon = 10^{-5}$对应的集合中仍有一些点，它们到任一特征值的距离都是$0.11$，是$10^{4}$倍的$\varepsilon$。随着$N$增大，特征值来回移动，而伪谱稳定到一个固定区域[@trefethen2005]。

::: figure fig:ept-pseudospectra-grcar {fig=c3-ept-pseudospectra-grcar width=0.9}
阶数为32的Grcar矩阵在$\varepsilon = 10^{-1}$、$10^{-3}$和$10^{-5}$时的$\Lambda_\varepsilon(G)$等值线，边界由$81 \times 71$个点的网格计算；由于$G$是实矩阵，图形关于实轴对称。黑点是特征值。
:::

## 网格上的计算

第二个定义提示我们在网格上画出$\sigma_{\min}(z I - A)$的等值线。在每个点做一次完整的奇异值分解需要$O(n^{3})$次浮点运算。如果$A = Q T Q^{*}$是Schur型，那么$z I - A$的奇异值就是三角矩阵$z I - T$的奇异值。对$(z I - T)^{*} (z I - T)$做一步逆迭代需要$O(n^{2})$次浮点运算。

::: algorithm alg:ept-pseudospectra-grid (网格上的伪谱)
1. 计算复 Schur 形式 $A = Q T Q^{*}$
2. 每个网格点$z$：
3. | $v \leftarrow$ 单位起始向量
4. | 重复直到估计值稳定：
5. | | 解$(z I - T)^{*} w = v$（下三角）和$(z I - T) u = w$（上三角）
6. | | $s \leftarrow \lVert u \rVert$, $v \leftarrow u / s$
7. | $\sigma_{\min}(z I - A) \leftarrow 1 / \sqrt{s}$
8. 画出$\log_{10} \sigma_{\min}$在水平$\log_{10} \varepsilon$处的等值线
:::

`Schur`在`examples/C3/pspec/`中用C1的移位QR算法计算$T$，`SigmaMin`执行第3到7行，`Grid`在一个网格上运行。测试检验$\varepsilon = 10^{-8}$的半径，并验证$\sigma_{\min}(z I - J)$只依赖于$\lvert z \rvert$。

不要先对$A$做平衡。平衡是一种非酉的对角相似变换，它会改变伪谱。

::: check chk:ept-pseudospectra
1. 描述$A = \operatorname{diag}(0, 1)$和$\varepsilon = 0.6$时的$\Lambda_\varepsilon(A)$。
2. 找出一个范数为$10^{-16}$的矩阵$E$，使得$0.1$成为$J_{16} + E$的特征值。
3. 为何酉相似变换不会改变伪谱？
:::

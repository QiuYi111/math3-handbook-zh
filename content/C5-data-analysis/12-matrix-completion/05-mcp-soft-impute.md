---
title: 软填充
---

数据含有噪声，数字数据也只是接近低秩。所以我们不要求$Z$与样本一致。我们在拟合度和核范数之间权衡，正如lasso在拟合度和1-范数之间权衡一样。

## 方法

对于$\lambda > 0$设
$$ f(Z) = \tfrac12 \lVert P_\Omega(Y - Z) \rVert_F^2 + \lambda \lVert Z \rVert_* . $$ {#eq:mcp-objective}
它是凸函数，并且存在极小点，因为当变量变大时$f(Z) \ge \lambda \lVert Z \rVert_*$无界增长。记其最小值为$f^*$。

::: definition def:mcp-soft-impute (软填充)
设$Y \in \mathbb{R}^{m \times n}$、$\Omega$为一组位置，$\lambda > 0$。**软填充**从矩阵$Z_0$出发，并重复
$$ Z_{k+1} = \mathcal{D}_\lambda \big( P_\Omega(Y) + P_{\Omega^\perp}(Z_k) \big) . $$
:::

::: lean def:mcp-soft-impute
:::

在$Z = 0$时，第1步得到$\mathcal{D}_\lambda(P_\Omega(Y))$，当$\lambda \ge \lambda_{\max} = \lVert P_\Omega(Y) \rVert_2$时它就是$0$。因此对一切更大的惩罚值，$0$都是不动点，也是极小点。

::: theorem thm:mcp-soft-impute (软填充使目标函数下降) {lean="none: this library has the descent only under a hypothesis on thresholding that it does not prove yet"}
设$(Z_k)$是从任意$Z_0$出发的软填充迭代。则：

1. 对每个$k$，$f(Z_{k+1}) \le f(Z_k) - \frac12 \lVert Z_{k+1} - Z_k \rVert_F^2$；
2. $\sum_{k \ge 0} \lVert Z_{k+1} - Z_k \rVert_F^2 \le 2 (f(Z_0) - f^*)$;
3. 步更新的不动点使$f$取最小值，$(Z_k)$的每个极限点也是如此，而极限点是存在的。
:::

::: proof
第一部分：填入$A_k = P_\Omega(Y) + P_{\Omega^\perp}(Z_k)$和$Q_k(Z) = \frac12 \lVert A_k - Z \rVert_F^2 + \lambda \lVert Z \rVert_*$。$A_k - Z$的两个部分分别位于$\Omega$和$\Omega$上，所以
$$ Q_k(Z) = f(Z) + \tfrac12 \lVert P_{\Omega^\perp}(Z_k - Z) \rVert_F^2 \ge f(Z) , \qquad Q_k(Z_k) = f(Z_k) . $$
由@thm:mcp-svt知，$Z_{k+1}$使$Q_k$最小，且由@prop:prox-characterization知$G = A_k - Z_{k+1} \in \lambda \partial \lVert Z_{k+1} \rVert_*$。所以$\lambda \lVert Z \rVert_* \ge \lambda \lVert Z_{k+1} \rVert_* + \langle G, Z - Z_{k+1} \rangle$，而$\frac12 \lVert A_k - Z \rVert_F^2 = \frac12 \lVert G \rVert_F^2 - \langle G, Z - Z_{k+1} \rangle + \frac12 \lVert Z - Z_{k+1} \rVert_F^2$。相加得$Q_k(Z) \ge Q_k(Z_{k+1}) + \frac12 \lVert Z - Z_{k+1} \rVert_F^2$。在$Z = Z_k$处，
$$ f(Z_k) = Q_k(Z_k) \ge Q_k(Z_{k+1}) + \tfrac12 \lVert Z_k - Z_{k+1} \rVert_F^2 \ge f(Z_{k+1}) + \tfrac12 \lVert Z_k - Z_{k+1} \rVert_F^2 . $$

*第二部分.* 对$k = 0, \dots, K - 1$把第一部分的不等式相加，并用$f(Z_K) \ge f^*$。

*第三部分.* $Z = \mathcal{D}_\lambda(P_\Omega(Y) + P_{\Omega^\perp}(Z))$成立时，$Z$是不动点。由@thm:mcp-svt和@prop:prox-characterization知，这等价于$P_\Omega(Y - Z) \in \lambda \partial \lVert Z \rVert_*$。$f$第一项的梯度是$-P_\Omega(Y - Z)$，所以由@prop:cvxf-subdifferential-rules知这表示$0 \in \partial f(Z)$，又由@prop:cvxf-optimality-subgradient知$Z$使$f$最小。由第一部分知$\lambda \lVert Z_k \rVert_* \le f(Z_0)$，所以迭代序列有界且有聚点。令$Z_{k_j} \to \bar Z$。步长$T$连续，因为由@thm:prox-firmly-nonexpansive知$\mathcal{D}_\lambda$是 firmly nonexpansive 的。由第二部分知$Z_{k_j + 1} - Z_{k_j} \to 0$，所以$T(\bar Z) = \lim T(Z_{k_j}) = \lim Z_{k_j + 1} = \bar Z$，即是不动点。
:::

## 随惩罚参数递减的路径

最优的$\lambda$事先并不知道。我们依次求解一串递减的惩罚参数，每次运行都从上次的解出发。在较大的$\lambda$处，解的秩很低，所以前面的运行代价小。

::: algorithm alg:mcp-soft-impute (沿路径的软填充)
输入：$Y$、$\Omega$的掩码、惩罚参数$\lambda_1 > \dots > \lambda_L$、容差$\varepsilon$以及步数上限$K$。
1. $Z \leftarrow 0$
2. 对$l = 1, \dots, L$：重复$Z' \leftarrow \mathcal{D}_{\lambda_l}(P_\Omega(Y) + P_{\Omega^\perp}(Z))$，然后$Z \leftarrow Z'$，直到对旧的$Z$满足$\lVert Z' - Z \rVert_F^2 \le \varepsilon \lVert Z \rVert_F^2$，或达到$K$步时停止
3. 返回解$Z_{\lambda_1}, \dots, Z_{\lambda_L}$
:::

包`complete`中的函数`SoftImpute`对单个惩罚参数执行第2步。它的循环如下：

```go file=examples/C5/complete/complete.go region=mcp-soft-impute
Zn, k, nuc := SVT(Fill(Y, M, Z), lam)
res.Objs = append(res.Objs, Objective(Y, M, Zn, lam, nuc))
d, z := 0.0, 0.0
for i, row := range Zn {
    for j, v := range row {
        d += (v - Z[i][j]) * (v - Z[i][j])
        z += Z[i][j] * Z[i][j]
    }
}
Z = Zn
res.Steps, res.Rank = it, k
if d <= tol*z {
    break
}
```

`Fill`构造出$P_\Omega(Y) + P_{\Omega^\perp}(Z)$，而`Path`在$\varepsilon = 10^{-9}$和$K = 2000$下对$j = 1, \dots, 14$运行惩罚参数序列$\lambda_j = \lambda_{\max} \, 0.7^j$。

## 数字数据

我们把@sec:mcp-opening的数字以$f = \frac12$为中心进行中心化，用每列观测值的均值完成$Y$，即中心化后的矩阵。然后$\lambda_{\max} = 308.75$。@fig:mcp-soft-impute从$Z_0 = 0$出发，在$\lambda_7 = 25.43$处运行软填充。第一个值是$f(Z_1) = 152889.3$，最小值是$f^* = 142162.45$，解的秩为48。正如第一部分所述，目标函数每一步都下降，而差距在100步后降到$10^{-2}$以下。

::: figure fig:mcp-soft-impute {fig=c5-mcp-soft-impute width=0.85}
软填充从$Z_0 = 0$出发，在$f = \frac12$和$\lambda_7 = 25.43$处对中心化数字运行的差距$f(Z_k) - f^*$，采用对数刻度。
:::

沿路径的14次运行合计只用了257步，热启动使大多数运行很短。@fig:mcp-path以灰度级给出均方根误差。在$\lambda_1 = 216.13$处，解的秩为4，隐藏项的误差为4.014，而列均值为4.332。在$\lambda_3 = 105.90$处，秩为16，误差为3.412。在$\lambda_{14} = 2.09$处，秩为57，隐藏项的误差为3.171，观测项的误差为0.066。较小的惩罚几乎精确拟合了样本，但在隐藏项上很少改进，因为这些数字的秩并不低。

::: figure fig:mcp-path {fig=c5-mcp-path width=0.85}
软填充在数字的隐藏项和观测项上的均方根误差，沿路径在$f = \frac12$处，对$\lambda$作对数坐标图。虚线为列均值。
:::

模拟矩阵的表现不同。设$M = A B^{\mathsf T}$的大小为$200 \times 200$、秩为5，其中$A$和$B$的元素是随机种子为5的标准正态随机数，并以随机种子为6的掩码在$q = 0.4$处观测它。这样保留了16015个元素，是$5 \cdot 395 = 1975$个自由度的8倍。沿路径$\lambda_{\max} 0.7^j$取$\varepsilon = 10^{-12}$，整个矩阵的相对误差在$j = 14$处为$1.0 \times 10^{-2}$，在$j = 30$处为$3.7 \times 10^{-5}$。当$\lambda \to 0$时，解趋近于@eq:mcp-nuclear-min的解，很小的误差说明这里的解就是$M$。

::: check chk:mcp-soft-impute
1. 证明：当$\lambda \ge \lVert P_\Omega(Y) \rVert_2$时，$Z = 0$是 soft-impute 的不动点。
2. 为什么 @thm:mcp-soft-impute 的第2部分能推出 $\lVert Z_{k+1} - Z_k \rVert_F \to 0$？
3. 为何观测值的误差在$\lambda \to 0$时趋于0，而隐藏值的误差不会？
:::

---
title: 佩特森、戈雷斯坦和齐尔勒
---

对于$1 \le \nu \le t$，设$H_\nu$为$\nu \times \nu$矩阵，其第$i$行第$j$列的元素为$S_{i+j-1}$。仅依赖于$i + j$的矩阵称为Hankel矩阵。递推式@eq:bwd-recurrence在未知量$\Lambda_1, \dots, \Lambda_w$中是线性的。它的前$w$个方程是
$$ H_w \, (\Lambda_w, \dots, \Lambda_1)^{\mathsf T} = -(S_{w+1}, \dots, S_{2w})^{\mathsf T} . $$ {#eq:bwd-pgz}
我们不知道$w$，但矩阵告诉我们。

::: theorem thm:bwd-pgz (错误的个数) {lean="none: needs the factorization of the Hankel matrix of the syndromes by Vandermonde matrices; the proof is long"}
设 $w \le t$。若 $w \ge 1$，则 $H_w$可逆。对于 $w < \nu \le t$，矩阵 $H_\nu$是奇异的。
:::

::: proof
设$V_\nu$是$\nu \times w$矩阵，其第$i$行第$l$列的元素为$X_l^{i-1}$，设$D$是对角矩阵，其元素为$Y_1 X_1, \dots, Y_w X_w$。则
$$ H_\nu = V_\nu D V_\nu^{\mathsf T} , $$ {#eq:bwd-hankel}
因为右端第$i$行第$j$列的元素是$\sum_l X_l^{i-1} \, Y_l X_l \, X_l^{j-1} = S_{i+j-1}$。矩阵乘积的秩最多等于$D$的秩，即$w$。所以$H_\nu$在$\nu > w$时是奇异的。对于$\nu = w$，矩阵$V_w$是一个具有互异$X_l$的方阵范德蒙德矩阵，因此它是可逆的（@prop:rsb-vandermonde）。矩阵$D$的元素都不为0。所以$H_w$是若干个可逆矩阵的乘积。
:::

对于$w = 0$，所有$H_\nu$均为0。@fig:bwd-hankel展示了因式分解。

::: figure fig:bwd-hankel {fig=d5-bwd-hankel width=1}
因式分解$H_3 = V_3 D V_3^{\mathsf T}$用于长度为$\operatorname{RS}_{16}[15, 9]$、含$t = 3$个错误的词。数字$e$代表$\alpha^e$，空单元格为0。中间矩阵大小为2，因此$H_3$是奇异的。阴影块为$H_2$，且可逆。
:::

::: algorithm alg:bwd-pgz (彼得森-戈伦斯坦-齐尔勒定位器)
1. 输入：综合征$S_1, \dots, S_{2t}$
2. 对于$\nu = t, t - 1, \dots, 1$：
3. | 如果$H_\nu$可逆：求解@eq:bwd-pgz，其中$w = \nu$，并输出$\Lambda = 1 + \Lambda_1 x + \dots + \Lambda_\nu x^\nu$
4. 输出 $\Lambda = 1$
:::

由定理可知，第一个可逆的$H_\nu$具有$\nu = w$，然后@eq:bwd-pgz仅有唯一解。一次消元需要$O(t^3)$次运算，最多有$t$次这样的运算。

在@ex:bwd-key中，有$H_2 = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$，其行列式为1。方程$\Lambda_2 + \Lambda_1 = -2$和$\Lambda_2 + 2\Lambda_1 = -2$给出$\Lambda_1 = 0$和$\Lambda_2 = 5$，如前所述。

## 从定位器到码字

第8.4至8.6节的解码器以相同的三个步骤结束。通过Chien搜索求解$\Lambda$的零点（@alg:ffc-roots）。计算$\Omega$模$x^{2t}$得到$\Lambda S$。然后通过形式导数$\Lambda'$计算错误值。

::: theorem thm:bwd-forney (福尼公式)
设 $w \ge 1$。对于 $1 \le l \le w$，
$$ Y_l = - \frac{\Omega(X_l^{-1})}{\Lambda'(X_l^{-1})} . $$ {#eq:bwd-forney}
:::

::: proof
乘积法则（@prop:sepn-derivative-rules）给出 $\Lambda' = -\sum_r X_r \prod_{m \ne r} (1 - X_m x)$。在 $x = X_l^{-1}$处，仅剩下包含 $r = l$的项，因此 $\Lambda'(X_l^{-1}) = -X_l \prod_{m \ne l} (1 - X_m X_l^{-1})$。这不等于0，而 @eq:bwd-omega-value除以它得到 $-Y_l$。
:::

::: lean thm:bwd-forney
:::

$\Lambda$与$\Omega$的一个公共常数因子无关。在@ex:bwd-key中，有$\Lambda' = 10x = 3x$。对于$X_1 = 3$，其倒数是5，且$Y_1 = -\Omega(5)/\Lambda'(5) = -6/1 = 1$。对于$X_2 = 4$，其倒数是2，且$Y_2 = -3/6 = 3$。

::: algorithm alg:bwd-forney (用Chien搜索和Forney公式纠错)
1. 输入：$y$与多项式$\Lambda$、$\Omega$，允许相差一个公共常数因子
2. 如果$\Lambda(0) = 0$或$\deg \Lambda > t$：报告失败
3. 对于$i = 0, \dots, n - 1$：若$\Lambda(\alpha^{-i}) = 0$，则从$y_i$中减去$-\Omega(\alpha^{-i})/\Lambda'(\alpha^{-i})$
4. 若找到的零点少于$\deg \Lambda$个，或有某个$\Lambda'(\alpha^{-i})$为0：报告失败
5. 计算新词的$n - k$校验值；若其不为0，则报错。
6. 输出新词
:::

::: lean alg:bwd-forney
:::

新词与$y$最多在$\deg \Lambda \le t$个位置上不同。因此，通过第5步的词是距离为至多$t$的码字。

::: check chk:bwd-pgz
1. 设$w \le t$，设$H_t$可逆。有多少个错误？
2. 在$\mathbb{F}_7$上取$t = 2$，校验值为$1, 2, 4, 1$。假设$w \le 2$。求$w$、$\Lambda$以及错误位置。
3. 为什么$\Lambda'(X_l^{-1}) \ne 0$？请用重根来回答。
:::

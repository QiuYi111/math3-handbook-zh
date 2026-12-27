---
title: 计算若尔当标准形
---

在$\mathbb{Q}$上，@alg:jor-structure能精确计算若尔当标准形：特征值通过分解$\chi_A$求出，每个秩都精确。在浮点运算中，同样的方法会失效。若尔当标准形不是关于矩阵的连续函数，矩阵中某一项末位数字的改变就可能使它改变。

取$A_\varepsilon = \begin{bmatrix} 0 & 1 \\ \varepsilon & 0 \end{bmatrix}$。对于$\varepsilon > 0$，它的特征值是$\pm \sqrt{\varepsilon}$，互不相同，所以$A_\varepsilon$可对角化，其若尔当标准形为$\operatorname{diag}(\sqrt{\varepsilon}, -\sqrt{\varepsilon})$。当$\varepsilon \to 0$时，这个若尔当标准形趋于零矩阵。但$A_0 = J_2(0)$不是零矩阵，也不与零矩阵相似。$A_\varepsilon$的若尔当标准形不趋于$A_0$的若尔当标准形。特征值的变化也很快：某一项改变$\varepsilon$，特征值就改变$\sqrt{\varepsilon}$；当$\varepsilon$很小时，这个变化大得多。块越大，这种影响越强。

::: proposition prop:jor-perturbation (一个扰动的若尔当块) {lean="none: the proof is a computation of the characteristic polynomial by an expansion along the first column, and it is long"}
设$n \geq 2$，设$\varepsilon \neq 0$，设$E$为$n \times n$矩阵，其$(n, 1)$位置为$1$，其余位置为$0$。则
$$ \chi_{N_n + \varepsilon E}(x) = x^n - \varepsilon. $$
所以$N_n + \varepsilon E$的特征值是$\varepsilon$的$n$个复$n$次方根，每个的模都是$|\varepsilon|^{1/n}$。
:::

::: proof
矩阵$xI - N_n - \varepsilon E$的对角线元素为$x$，对角线上方紧邻的元素为$-1$，$(n, 1)$位置为$-\varepsilon$，其余位置为$0$。按第一列展开其行列式。$(1, 1)$位置的元素$x$的余子式与它形状相同但去掉了角，是上三角矩阵，行列式为$x^{n-1}$。$(n, 1)$位置的元素$-\varepsilon$的符号为$(-1)^{n+1}$，其子式是下三角矩阵，对角线元素为$-1$，所以等于$(-1)^{n-1}$。行列式为$x \cdot x^{n-1} + (-\varepsilon)(-1)^{n+1}(-1)^{n-1} = x^n - \varepsilon$。
:::

取$n = 10$和$\varepsilon = 10^{-10}$。某一项改变$10^{-10}$，重数为$10$的特征值$0$变成圆$|z| = 0.1$上的十个不同特征值（@fig:jor-unstable）。扰动后的矩阵特征值互不相同，所以它的若尔当标准形是对角形，由一个大小为$10$的块变成一个块大小均为$1$的十个块。

::: figure fig:jor-unstable {fig=a2-jor-unstable width=0.85}
复平面中$N_{10} + \varepsilon E$的特征值。当$\varepsilon = 10^{-10}$时，它们在半径为$0.1$的圆上；当$\varepsilon = 10^{-5}$时，在半径为$10^{-1/2} \approx 0.32$的圆上。未扰动的矩阵$N_{10}$只有一个特征值$0$。
:::

电脑以双精度存储每一项，相对误差约为$10^{-16}$。根据该命题，大小为$n$的若尔当块中的特征值可能移动约$(10^{-16})^{1/n}$，当$n = 2$时这约为$10^{-8}$，当$n = 16$时约为$0.1$。因此，含有大若尔当块的矩阵，其计算出的特征值会聚成一团，而不是一个重复值。矩阵$A$和@ex:jor-four含有一个大小为$3$的块和一个大小为$1$的块，所以它的三个计算特征值可能移动约$(10^{-16})^{1/3} \approx 5 \cdot 10^{-6}$。在一台电脑上，NumPy 返回了$2$和三个与$2$相距$1.3 \cdot 10^{-5}$的不同数值。这些数值取决于数值库：在另一台电脑上，最大距离是$2.2 \cdot 10^{-8}$。计算秩也有同样的问题：秩是非零主元的个数，而大小为$10^{-12}$的主元可能是舍入后的$0$，也可能确实是小数。

::: remark rem:jor-generic (典型的矩阵都可对角化)
该命题也说明了另一面。在每个复矩阵附近，都存在一个特征值互异的矩阵，而这样的矩阵是可对角化的（@cor:jor-complex和@thm:jor-existence的第2部分）。因此，可对角化的矩阵在复$n \times n$矩阵空间中是稠密的，随机矩阵可对角化的概率为$1$。若矩阵具有某种结构（例如伴随矩阵、微分算子的矩阵或具有重特征值的马尔可夫链矩阵），则其若尔当标准型很重要；而对于随机矩阵，则不重要。
:::

出于这些原因，数值软件不计算若尔当标准形。Golub 和 Wilkinson 在 1976 年研究了这个问题 [@golubwilkinson1976]。他们的结论是：数值算法必须设定一个容差，来决定哪些特征值算作相等，而结论取决于这个容差。实际中程序使用另外两个工具。第 9 章的舒尔形是通过酉基变换得到的三角形，在浮点运算中稳定。A1 中的奇异值衡量一个矩阵离低秩矩阵有多远。对于精确数据和证明，若尔当标准形仍然是合适的工具。

::: pitfall pit:jor-numerical (一个计算出的若尔当标准形)
先用浮点数计算特征值，再舍入以判断哪些相等的程序，可能返回错误的若尔当标准形。对于整数矩阵等精确输入，要用精确算术计算：在$\mathbb{Q}$上分解$\chi_A$，并在$\mathbb{Q}$上或由$\lambda$生成的域上计算$(A - \lambda I)^k$的秩。
:::

::: check chk:jor-computing
设$n = 4$和$\varepsilon = 10^{-8}$。求$N_4 + \varepsilon E$的特征值的模，并与$N_4$的变化大小比较。
:::

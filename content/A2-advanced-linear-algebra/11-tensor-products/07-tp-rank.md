---
title: 张量秩与快速矩阵乘法
---

学校的方法计算两个$n \times n$矩阵的乘积，需要$n^3$次乘法和$n^3 - n^2$次加法。1969年，施特拉森发现了一种用7次乘法代替8次乘法来计算两个$2 \times 2$矩阵乘积的方法，并用它把$n \times n$矩阵乘积的运算量降到约$n^{2.81}$次[@strassen1969]。本节说明，他的发现是关于有三个因子的张量的秩的命题，并且这类秩的每个上界都给出矩阵乘法运算量的一个上界。

## 双线性映射与张量

设$U$、$V$和$W$都是有限维的。由@thm:tp-universal，双线性映射$\beta : U \times V \to W$是线性映射$L : U \otimes V \to W$，且$\beta(a, b) = L(a \otimes b)$。由@thm:tp-hom和@thm:tp-isomorphisms的规则，线性映射$U \otimes V \to W$就是
$$ (U \otimes V)^{*} \otimes W \cong U^{*} \otimes V^{*} \otimes W, $$ {#eq:tp-bilinear-tensor}
而满足$u \in U^{*}$、$v \in V^{*}$、$w \in W$的纯张量$u \otimes v \otimes w$就是双线性映射$(a, b) \mapsto u(a)\,v(b)\,w$。所以，把$\beta$的张量写成$r$个纯张量之和，等同于写成
$$ \beta(a, b) = \sum_{k=1}^{r} u_k(a)\, v_k(b)\, w_k \qquad \text{for all } a \in U,\ b \in V. $$ {#eq:tp-bilinear-algorithm}
把@eq:tp-bilinear-algorithm看作程序：它计算$a$的$r$个线性形式和$b$的$r$个线性形式，把它们两两相乘，再返回这$r$个乘积的组合。这些线性形式及其组合只需要加法和数乘，因此$\beta$的张量的秩，就是这种形式的程序所需的最少乘积个数。

其中最关键的是矩阵乘积。对于$m \times n$矩阵$A$和$n \times p$矩阵$B$，设$E_{ij}$为矩阵单位，$E^{*}_{ij}$为对偶基，使得$E^{*}_{ij}(A) = a_{ij}$。由于$(AB)_{il} = \sum_j a_{ij} b_{jl}$，$(A, B) \mapsto AB$的张量是
$$ \langle m, n, p \rangle = \sum_{i=1}^{m} \sum_{j=1}^{n} \sum_{l=1}^{p} E^{*}_{ij} \otimes E^{*}_{jl} \otimes E_{il}, $$ {#eq:tp-matmul-tensor}
这是$mnp$个纯张量之和。这就是学校里的方法，它表明$\langle m, n, p \rangle$的秩至多为$mnp$。对于$2 \times 2$矩阵，这个数是8。

## 施特拉森的七个乘积

::: proposition prop:tp-strassen (斯特拉森恒等式)
设$A$和$B$是$2 \times 2$矩阵，元素$A_{ij}$、$B_{ij}$属于环（该环不必交换）。构造七个乘积
$$ \begin{aligned} M_1 &= (A_{11} + A_{22})(B_{11} + B_{22}), & M_2 &= (A_{21} + A_{22}) B_{11}, & M_3 &= A_{11}(B_{12} - B_{22}), \\ M_4 &= A_{22}(B_{21} - B_{11}), & M_5 &= (A_{11} + A_{12}) B_{22}, & M_6 &= (A_{21} - A_{11})(B_{11} + B_{12}), \\ M_7 &= (A_{12} - A_{22})(B_{21} + B_{22}). \end{aligned} $$ {#eq:tp-strassen-products}
那么$C = AB$的元素是
$$ C_{11} = M_1 + M_4 - M_5 + M_7, \quad C_{12} = M_3 + M_5, \quad C_{21} = M_2 + M_4, \quad C_{22} = M_1 - M_2 + M_3 + M_6. $$ {#eq:tp-strassen-sums}
因此$\langle 2, 2, 2 \rangle$的秩至多为7。
:::

::: proof
展开每一项乘积，并在每一项中保持$A$的位置不变。对于$C_{12}$、$M_3 + M_5 = A_{11}B_{12} - A_{11}B_{22} + A_{11}B_{22} + A_{12}B_{22} = A_{11}B_{12} + A_{12}B_{22}$和@exr:tp-strassen-expand，其余三项也作同样处理。没有步骤改变两个因子的顺序，因此该证明在每一个环中成立。每个$M_k$是$u_k(A)\,v_k(B)$对线性形式$u_k$和$v_k$的成立，而@eq:tp-strassen-sums将$AB = \sum_{k=1}^{7} u_k(A)\, v_k(B)\, W_k$表示为固定矩阵$W_k$的 entries$0$和$\pm 1$。这是@eq:tp-bilinear-algorithm与$r = 7$的结合。
:::

::: lean prop:tp-strassen
:::

@fig:tp-strassen-products画出了七个纯张量$u_k \otimes v_k \otimes W_k$。图脚本验证，当$m = n = p = 2$时，它们的和是@eq:tp-matmul-tensor，这给出了@prop:tp-strassen的第二个证明。

::: figure fig:tp-strassen-products {fig=a2-tp-strassen-products width=1}
施特拉森的七个乘积。第$k$行给出$A$、$B$和$C$各块的三个$2 \times 2$网格。在前两个网格中，标有$+$或$-$的格子以该符号作为$M_k$的因子之一。在第三个网格中，标出的格子是$C$的一个元素，它加上$+M_k$或$-M_k$。每一行是一个纯张量$u_k \otimes v_k \otimes W_k$，七行相加得到乘积的张量$\langle 2, 2, 2 \rangle$。
:::

@prop:tp-strassen中的环可以是矩阵环。所以，如果$n$是偶数，可以把$A$和$B$切成四个大小为$n/2$的块，用同样的方法计算七个块的乘积，再按@eq:tp-strassen-sums把$C$组装起来。A1的块乘法规则（@prop:block-product）说明，结果是$AB$。

::: algorithm alg:tp-strassen (斯特拉森乘积)
1. 设$A$和$B$是$n \times n$矩阵，设$c$为截断大小
2. 如果$n \le c$，就用学校的方法返回$AB$
3. 如果$n$是奇数，就给$A$和$B$各加一行零行和一列零列，执行本算法，再删去结果的最后一行和最后一列。
4. 将$A$和$B$切成四个大小为$n/2$的块
5. @eq:tp-strassen-products中的每个$M_1, \dots, M_7$，都用本算法计算。
6. 由@eq:tp-strassen-sums构成四个块$C$，并返回$C$
:::

兰兰在`examples/A2/strassen/strassen.go`中的Go函数`Strassen`遵循以下步骤。

计算$n = 2^k$和截断值$c = 1$的操作次数。设$T(n)$为数的加、减和乘的次数。第5步做10个块和，第6步做8个，每个都有$(n/2)^2$个元素，所以
$$ T(1) = 1, \qquad T(n) = 7\,T(n/2) + 18 \left(\frac{n}{2}\right)^{2}. $$
解为$T(n) = 7 n^{\log_2 7} - 6 n^2$。由$\log_2 7 \approx 2.807$，这等于$O(n^{2.81})$，与学校方法的$2n^3 - n^2$矛盾。多出的加法使斯特拉森方法的操作次数只有从$n = 1024$起才更少，所以更好的做法是在某个截断值处停下。在下方使用学校方法时，斯特拉森方法做一步需要$7\bigl(2(n/2)^3 - (n/2)^2\bigr) + 18(n/2)^2 = \tfrac74 n^3 + \tfrac{11}{4} n^2$次运算，只要$n > 15$，就少于$2n^3 - n^2$。

运算次数并不等于运行时间。@fig:tp-strassen-speed显示两个 Go 函数在单核上的时间，截断值为64。从$n = 1536$起，斯特拉森乘积更快，在$n = 2048$时快1.51倍，而乘法次数的预测值为$(8/7)^5 \approx 1.95$。`Strassen`中每个块和都会分配一个新矩阵，而使用该方法的库就地做这些加法。

::: figure fig:tp-strassen-speed {fig=a2-tp-strassen-speed width=1}
学校乘积`Plain`和`Strassen`的时间，截断值为64，取自`examples/A2/strassen`的测试，在 AMD EPYC 服务器的单个核心上，使用 Go 1.26。(a) 两个时间，单位为秒，对$n$作图，均用对数刻度。(b) `Plain`的时间除以`Strassen`的时间：斯特拉森乘积在直线1上方时更快，曲线在$n = 1024$和$n = 1536$之间穿过这条线。
:::

## 矩阵乘法的指数

::: definition def:tp-omega (矩阵乘法的指数) {lean="none: the definition counts the arithmetic operations of an algorithm, and Mathlib has no model of algebraic algorithms and their cost"}
域$F$上的**矩阵乘法指数**是满足以下条件的所有$\tau$的下确界$\omega$：域$F$上的两个$n \times n$矩阵可以用$O(n^{\tau})$次在$F$中的加、减和乘来相乘。
:::

该乘积有$n^2$个项，每个项至少需要一次运算，因此$2 \le \omega \le 3$。斯特拉森算法给出$\omega \le \log_2 7$。同样的证明对所有双线性算法都成立。

::: theorem thm:tp-rank-omega (秩给出指数的界) {lean="none: the statement uses the exponent of matrix multiplication, which needs a model of algorithms and their cost that Mathlib does not have"}
如果张量$\langle m, m, m \rangle$的秩至多为$r$，那么$\omega \le \log_m r$。
:::

::: proof
设$AB = \sum_{k=1}^{r} u_k(A)\, v_k(B)\, W_k$为$m \times m$矩阵的乘法，如@eq:tp-bilinear-algorithm所示，并设$s$为除了$r$个乘积之外，它所用的加法次数和乘以常数的次数。取$B = I$，矩阵$W_k$张成全体$m \times m$矩阵，所以$r \ge m^2$。每个乘积都在左侧保留来自$A$的因子，所以当元素为块时，公式仍然成立。当$n = m^k$时，把矩阵分成$m^2$块，每块为$m^{k-1}$，并递归地应用这个公式。代价满足$C(0) = 1$，并且
$$ C(k) \le r\, C(k-1) + s\, m^{2(k-1)}. $$
由于$r \ge m^2$，这给出$C(k) \le (1 + sk)\, r^k = (1 + s \log_m n)\, n^{\log_m r}$。其他尺寸$n$用零填充，所以对于任何$\varepsilon > 0$，代价都是$O(n^{\tau + \varepsilon})$，其中$\tau = \log_m r$。
:::

这把关于所有尺寸$n$的问题，变成了关于固定张量秩的问题。$\langle 2, 2, 2 \rangle$的秩恰好是7@winograd1971。$\langle 3, 3, 3 \rangle$的秩未知；如果它的秩不超过21，就会超越$\log_2 7$。

1979年以后，$\omega$的各种界用的是小秩张量的极限，比如@eq:tp-w-tensor中的张量$t$。@fig:tp-omega-bounds按年份列出了记录。Coppersmith 和 Winograd 在1990年给出的界$\omega < 2.3755$保持了二十年。截至2026年12月，已发表的最好界是2025年的$\omega < 2.371339$[@almanduan2025]。用同样的方法，2026年的预印本只是改动了后面的位，例如改到了$2.371177$[@dupont2026]。有人猜想$\omega = 2$。OpenAI 的两篇预印本提出了别的结论：$\omega \le \frac94$优于$\mathbb{C}$，日期为2026年10月2日[@openai2026t]；$\omega = \frac94$优于所有域，日期为2026年11月24日[@openai2026u]。如果第二个结论成立，这个猜想就是错的。写本章时它们还没有经过同行评审，本章没有使用它们。

::: figure fig:tp-omega-bounds {fig=a2-tp-omega-bounds width=0.85}
按发表年份列出的$\omega$的上界，从1969年斯特拉森的$\log_2 7 \approx 2.807$到2025年的$2.371339$。每个点是一个已发表的上界，阶梯线表示到该年为止最好的上界。底边2是下界，虚线3代表学校方法。论文列表在图脚本旁边的数据文件里。
:::

这些界中隐藏的常数太大，只有矩阵大到任何计算机都存不下时，这些方法才划算。斯特拉森方法是例外，但它在精度上有代价。它的舍入误差只能按$\|A\|\,\|B\|$来估计，所以$AB$中一个很小的元素可能丢掉所有有效数字[@higham2002，第23章]。第14章会再讨论浮点数的误差。

::: check chk:tp-rank
1. 用@prop:tp-strassen的七个乘积计算$AB$，其中$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$、$B = \begin{bmatrix} 5 & 6 \\ 7 & 8 \end{bmatrix}$。
2. 一个算法若用 23 次乘法乘两个$3 \times 3$矩阵，会给出$\omega$的什么上界？这个上界是否优于$\log_2 7$？
3. 为何@thm:tp-rank-omega的证明需要允许矩阵的元素不交换？
:::

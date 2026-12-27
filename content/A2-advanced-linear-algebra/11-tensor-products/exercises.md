---
title: 练习
---

::: exercise exr:tp-coordinates {level=1}
在$F^2 \otimes F^3$中，设$e_1, e_2$和$f_1, f_2, f_3$是标准基。

1. 将$(e_1 + 2e_2) \otimes (f_1 - f_3)$写在基$e_i \otimes f_j$下，并写成$2 \times 3$的系数表。
2. 将$t = 2\, e_1 \otimes f_1 + e_1 \otimes f_2 + 4\, e_2 \otimes f_1 + 2\, e_2 \otimes f_2$表示为一个纯张量$v \otimes w$。
3. $e_1 \otimes f_1 + e_1 \otimes f_2 + e_2 \otimes f_2$是纯张量吗？
:::

::: exercise exr:tp-complexify {level=1}
设 $R = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$ 与 $0 < \theta < \pi$。

1. 证明$u = (1, -i)$是$R_{\mathbb{C}}$的特征向量，并求其特征值。
2. 把$u = x + iy$写成$x$加$y$乘以 i 的形式，并验证公式@eq:tp-real-plane。
3. @prop:tp-real-plane给出了哪个平面？$R$在基$x, y$下的矩阵是什么？
:::

::: exercise exr:tp-strassen-expand {level=1}
由@eq:tp-strassen-products展开$M_1 + M_4 - M_5 + M_7$、$M_2 + M_4$和$M_1 - M_2 + M_3 + M_6$，每一项都把来自$A$的因子放在左边。验证它们分别是$AB$的元素$C_{11}$、$C_{21}$和$C_{22}$。
:::

::: exercise exr:tp-rank-2x2 {level=2}
$F^2 \otimes F^2$中的张量是$t = \sum_{i, j} t_{ij}\, e_i \otimes e_j$。

1. 证明：当且仅当$t \ne 0$且$t_{11} t_{22} - t_{12} t_{21} = 0$时，$t$的秩为1。
2. 求$e_1 \otimes e_2 - e_2 \otimes e_1$和$2\, e_1 \otimes e_1 + 6\, e_1 \otimes e_2 + e_2 \otimes e_1 + 3\, e_2 \otimes e_2$的秩，并将它们各自表示为那么多纯张量的和。
3. 在有两个元素的域$\mathbb{F}_2$上，$\mathbb{F}_2^2 \otimes \mathbb{F}_2^2$有16个元素。其中有多少个是纯张量？
:::

::: exercise exr:tp-kronecker-eigen {level=2}
1. 设 $A = \begin{bmatrix} 2 & 1 \\ 0 & 3 \end{bmatrix}$ 和 $B = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$。求 $A \otimes B$ 与 $A \otimes I_2 + I_2 \otimes B$ 的特征值。$A \otimes B$ 可逆吗？
2. 设$L$为$n \times n$矩阵，对角线上是2，次对角线上是$-1$，其余位置是0。它的特征值是$2 - 2\cos\bigl(k\pi/(n+1)\bigr)$，其中$k = 1, \dots, n$。矩阵$L \otimes I_n + I_n \otimes L$是$n \times n$个格点上的离散拉普拉斯矩阵。求它的特征值，以及$n = 3$时的最小特征值。
:::

::: exercise exr:tp-sylvester-solve {level=2}
设 $A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$ 和 $C = \begin{bmatrix} 3 & 4 \\ 3 & 4 \end{bmatrix}$。

1. 对于$B = \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$，写出系统@eq:tp-sylvester的$4 \times 4$矩阵，并求解$AX + XB = C$。
2. 对于$B' = \begin{bmatrix} -1 & 0 \\ 0 & 5 \end{bmatrix}$，证明$AX + XB' = C$有无穷多解，并找出一个矩阵$C'$，使得$AX + XB' = C'$无解。用@cor:tp-sylvester解释这两个事实。
:::

::: exercise exr:tp-distributive {level=2}
设$V_1$、$V_2$和$W$为有限维的。

1. 证明@thm:tp-isomorphisms中的第四个同构：恰有一个线性映射$\psi : (V_1 \oplus V_2) \otimes W \to (V_1 \otimes W) \oplus (V_2 \otimes W)$满足$\psi((v_1 + v_2) \otimes w) = (v_1 \otimes w, v_2 \otimes w)$，且它是同构。（用$v_1 + v_2$表示$V_1 \oplus V_2$中的元素$(v_1, v_2)$。）
2. 推导出$F^k \otimes W$同构于$k$个$W$的直和。
:::

::: exercise exr:tp-unique {level=2}
设$(T, \otimes)$和$(T', \otimes')$是$V$与$W$的两个张量积，设$\varphi : T \to T'$和$\psi : T' \to T$是满足$\varphi(v \otimes w) = v \otimes' w$和$\psi(v \otimes' w) = v \otimes w$的线性映射。

1. 把$T$的泛性质用于双线性映射$\otimes$本身，推出$\psi \circ \varphi$是$T$上的恒等映射。
2. 证明$\varphi$是同构，从而完成@thm:tp-universal的第2部分。
:::

::: exercise exr:tp-rank-matrix {level=2}
详细证明@prop:tp-rank-matrix。

1. 若$t$是$r$个纯张量的和，则其系数矩阵$C$的秩至多为$r$。
2. 若$\operatorname{rank} C = r$，使用$C$的列空间的一组基，将$t$表示为$r$个纯张量的和。
:::

::: exercise exr:tp-associative {level=2}
证明@thm:tp-isomorphisms的第二个同构定理。

1. 对固定的$w \in W$，求一个线性映射$L_w : U \otimes V \to U \otimes (V \otimes W)$，使$L_w(u \otimes v) = u \otimes (v \otimes w)$。
2. 证明$(x, w) \mapsto L_w(x)$在$(U \otimes V) \times W$上是双线性的，并推导出一个满足$\alpha((u \otimes v) \otimes w) = u \otimes (v \otimes w)$的线性映射$\alpha$。
3. 用基来证明$\alpha$是同构。
:::

::: exercise exr:tp-complexify-basis {level=2}
详细证明@prop:tp-complex-basis：说明第1部分中的$x$和$y$是唯一的，张量$1 \otimes e_k$在$\mathbb{C}$上线性无关，且$T_{\mathbb{C}}$的矩阵就是$T$的矩阵。
:::

::: exercise exr:tp-kronecker-eigen-proof {level=2}
完成@prop:tp-kronecker-eigen的证明。证明$R \otimes R'$是上三角矩阵，对角元为$\lambda_i \mu_k$，且同一个相似变换将$A \otimes I_m + I_n \otimes B$变为对角元为$\lambda_i + \mu_k$的上三角矩阵。
:::

::: exercise exr:tp-trace-cyclic {level=2}
设$V$和$W$为有限维的，$T : V \to W$，$S : W \to V$。

1. 设$T = \Phi(\alpha \otimes w)$和$S = \Phi(\gamma \otimes v)$，其中$\alpha \in V^{*}$，$w \in W$，$\gamma \in W^{*}$和$v \in V$。计算$ST$和$TS$在$\Phi$下的像，并用@prop:tp-trace-contraction证明$\operatorname{tr}(ST) = \operatorname{tr}(TS)$。
2. 对所有$S$和$T$，推出$\operatorname{tr}(ST) = \operatorname{tr}(TS)$。
3. 证明$\operatorname{tr}(ABC) = \operatorname{tr}(CAB)$对方阵成立，并找出满足$\operatorname{tr}(ABC) \ne \operatorname{tr}(BAC)$的$2 \times 2$矩阵。
:::

::: exercise exr:tp-sym-alt {level=2}
设$V$在满足$2 \ne 0$的域上以$e_1, \dots, e_n$为基，令$\sigma : V \otimes V \to V \otimes V$为交换映射$v \otimes w \mapsto w \otimes v$。设$\mathrm{Sym}$为满足$\sigma t = t$的张量组成的集合，$\mathrm{Alt}$为满足$\sigma t = -t$的张量组成的集合。

1. 证明 $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$。
2. 证明：满足$i \le j$的张量$e_i \otimes e_j + e_j \otimes e_i$构成$\mathrm{Sym}$的一组基，满足$i < j$的张量$e_i \otimes e_j - e_j \otimes e_i$构成$\mathrm{Alt}$的一组基。求这两个空间的维数。
3. 在@eq:tp-matrices下，哪些矩阵对应于$\mathrm{Sym}$和$\mathrm{Alt}$？
4. 在$\mathbb{F}_2$上，证明$e_1 \otimes e_1$同时属于两个集合。第1部分的证明中哪一步失效了？
:::

::: exercise exr:tp-strassen-speed {level=2 compute=true}
测试`TestCrossover`在`examples/A2/strassen`中测量`Plain`和`Strassen`，并为每种规模打印一行。用`examples`文件夹中的`STRASSEN_TIMES=1 GOMAXPROCS=1 go test -run TestCrossover -v ./A2/strassen/`在你的电脑上运行它。

1. 找出在你的计算机上斯特拉森法开始更快的矩阵规模，并与@fig:tp-strassen-speed比较。
2. 将截断值从64改为16、32、128和256，并重复实验。在$n = 1024$时哪个截断值最好？
3. 修改函数`add`和`sub`，使它们写入每一层只分配一次的矩阵，然后重新测量。
:::

::: exercise exr:tp-lean-finrank {level=2 lean=true}
在 Mathlib 中，两个模的张量积是 `TensorProduct R M N`，记作 `M ⊗[R] N`。定理 `Module.finrank_tensorProduct`说明张量积的`finrank`等于`finrank`的两个值的乘积，而`Module.finrank_fin_fun`说明`finrank R (Fin n → R) = n`。

1. 陈述并用 Lean 证明 `Module.finrank ℚ ((Fin 2 → ℚ) ⊗[ℚ] (Fin 3 → ℚ)) = 6`。
2. 说明这一步检验了@thm:tp-basis的哪一部分，没有检验哪一部分。
:::

::: lean exr:tp-lean-finrank
:::

::: exercise exr:tp-lean-trace {level=3 lean=true}
在 Mathlib 中，`A ⊗ₖ B`是矩阵的克罗内克积（在`open scoped Kronecker`之后），按数对索引，而`Matrix.trace_kronecker`是@prop:tp-kronecker-rules中的第4条规则。

1. 在 Mathlib 中查找 `Matrix.trace_kronecker` 和 `Matrix.det_kronecker`，并将它们的陈述与 @prop:tp-kronecker-rules 和 @prop:tp-kronecker-det 进行比较。为什么 `det_kronecker` 需要交换环，而 `trace_kronecker` 不需要？
2. 证明交换环上方阵的`Matrix.trace (A ⊗ₖ B) = Matrix.trace A * Matrix.trace B`，不用`trace_kronecker`。（引理`Matrix.kronecker_apply`、`Fintype.sum_prod_type`和`Finset.sum_mul_sum`会有帮助。）
:::

::: lean exr:tp-lean-trace
:::

::: exercise exr:tp-rank-r-vs-c {level=3}
设$t = e_1 \otimes e_1 \otimes e_1 - e_1 \otimes e_2 \otimes e_2 - e_2 \otimes e_1 \otimes e_2 - e_2 \otimes e_2 \otimes e_1$属于$\mathbb{R}^2 \otimes \mathbb{R}^2 \otimes \mathbb{R}^2$。写出$t = e_1 \otimes S_1 + e_2 \otimes S_2$，其中$S_1, S_2 \in \mathbb{R}^2 \otimes \mathbb{R}^2$按@eq:tp-matrices看作$2 \times 2$矩阵。

1. 验证$t = (e_1 + e_2) \otimes e_1 \otimes e_1 + (e_2 - e_1) \otimes e_2 \otimes e_2 - e_2 \otimes (e_1 + e_2) \otimes (e_1 + e_2)$，使得$t$在$\mathbb{R}$上的秩至多为3。
2. 求实数$s$和$u$对应的$\det(sS_1 + uS_2)$。
3. 假设$t = a_1 \otimes M_1 + a_2 \otimes M_2$，其中$a_k \in \mathbb{R}^2$，且矩阵$M_k$的秩至多为1。求实数$(s, u) \ne (0, 0)$，使$sS_1 + uS_2$是$M_2$的倍数，并与第2部分推出矛盾。由此得出$t$在$\mathbb{R}$上的秩为3。
4. 取$\mathbb{C}^2$中的$z = e_1 + i e_2$和$\bar z = e_1 - i e_2$，证明$t = \tfrac12\, z \otimes z \otimes z + \tfrac12\, \bar z \otimes \bar z \otimes \bar z$。所以$t$在$\mathbb{C}$上的秩为2。
:::

::: exercise exr:tp-c-tensor-c {level=3}
按@def:tp-complexification的做法，用左因子将$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$构成复向量空间，于是它是实平面$\mathbb{C}$的复化。

1. 证明存在唯一的实线性映射$\psi : \mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \to \mathbb{C}^2$满足$\psi(z \otimes w) = (zw, z\bar w)$，且它是复线性的。
2. 在实基 $1 \otimes 1$、$1 \otimes i$、$i \otimes 1$、$i \otimes i$上计算 $\psi$，并证明 $\psi$是同构。
3. 找出被$\psi$映到$(1, 0)$和$(0, 1)$的张量。
4. 实平面$\mathbb{C}$上乘以$i$的算子$J$的矩阵为$\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$。证明第3部分中的两个张量是$J_{\mathbb{C}}$的特征向量，并求出特征值。
:::

::: exercise exr:tp-winograd {level=4 source=winograd1971}
证明张量$\langle 2, 2, 2 \rangle$的@eq:tp-matmul-tensor的秩恰好为7：不存在任何双线性算法能用六个乘积将两个$2 \times 2$矩阵相乘。参考Winograd的论文。一种方法从一个包含六个项的分解出发，并选择一个在$A$中线性形式不为零的乘积项。然后将$A$限制在该线性形式的核上，从而得到一个乘积项更少的双线性映射。对该映射仍需产生的输出数量进行计数，即可得出矛盾。
:::

::: exercise exr:tp-alphatensor {level=4 source=fawzi2022 compute=true}
一个包含$r$项的$\langle n, n, n \rangle$分解是由三个大小为$n^2 \times r$的矩阵$U$、$V$、$W$构成的：第$k$列包含$u_k$、$v_k$和$W_k$的系数。

1. 编写一个程序来检验分解：对所有$i, j, j', l, i', l'$，当$j = j'$、$i = i'$和$l = l'$都成立时，将$\sum_k U[(i, j), k]\, V[(j', l), k]\, W[(i', l'), k]$与1比较，否则与0比较。让程序在整数和模2下运行。
2. 用斯特拉森的分解检验，分解从@fig:tp-strassen-products中读取；再用两层斯特拉森法得到的$4 \times 4$矩阵的49项分解检验。
3. Fawzi 等人在论文中发表了他们的分解。取$\langle 4, 4, 4 \rangle$在模2下含47项的分解，用你的程序检验。
:::

## 讨论

- 有三个下标的张量是一盒数，许多关于矩阵的结论对这样的数盒不成立：秩很难计算，它依赖于域，取极限还可能使秩升高。讨论你会最怀念矩阵的哪个性质，以及矩阵的证明为什么不能推广过来。
- 斯特拉森法对大矩阵更快，但有些元素会损失精度；而$\omega$的更快算法从未被实际使用。讨论指数更小的算法为什么实际中值得付出代价。
- 用@fig:tp-contraction中的绳图，不用下标，也不用求和，把恒等式$\operatorname{tr}(ST) = \operatorname{tr}(TS)$教给某人。
- 小项目：在海报上画出斯特拉森算法的七个乘积，如@fig:tp-strassen-products所示，并用颜色展示$C$中的四个元素如何组合而成。或者在电脑上测量斯特拉森方法的性能（@exr:tp-strassen-speed），并展示交叉点的图表。

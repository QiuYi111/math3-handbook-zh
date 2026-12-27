---
title: 练习
---

::: exercise exr:symb-distance {level=1}
令$s = \overline{01}$、$t = \overline{0}$和$r = 0\overline{1}$代入$\Sigma_2$。

1. 计算 $d(s, t)$、$d(t, r)$ 和 $d(s, r)$，使用 @eq:symb-metric，并检验三个点的三角不等式。
2. 求最大的 $n$ 与 $r \in [s_0 \ldots s_{n-1}]$，并将 $d(s, r)$ 与 @prop:symb-cylinders 的界限进行比较。
3. 让 $\beta \colon \Sigma_4 \to \Sigma_2$ 将每个符号 $j$ 写成其两个二进制数字，因此 $\beta(2\,0\,3\ldots) = 10\,00\,11\ldots$。证明 $\beta$ 是一个同胚。
:::

::: exercise exr:symb-period-three {level=1}
1. 列出八个点 $s \in \Sigma_2$ 与 $\sigma^3(s) = s$，并将它们分组为 $\sigma$ 的轨道。
2. 通过映射 $\pi(s) = \sum_k s_k 2^{-(k+1)} \bmod 1$ 的 @sec:symb-markov，找出所给圆上的点，与在 @prop:orb-doubling-periodic 中 doubling 映射的周期为 $3$ 的点进行比较。为什么只有七个？
3. 兰兰的移位$\Sigma_3$有多少个素周期为$3$的点？它们形成多少个轨道？
:::

::: exercise exr:symb-golden-trace {level=1}
设$A = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$为黄金均移的矩阵。

1. 计算 $A^2$、$A^4$ 和 $A^5$，并证明 $\operatorname{tr} A^5 = 11$。
2. 列出黄金均移的 $11$ 点，即由 $\sigma^5(s) = s$ 组成的重复长度为 $5$ 的词，其中不包含 $11$，且在末尾附近出现。
3. 证明$\operatorname{tr} A^n = \varphi^n + (-1/\varphi)^n$，并验证$n = 5$处的值。
:::

::: exercise exr:symb-prime-six {level=2}
1. 使用@eq:orb-divisor-sum和@thm:symb-shift求移位$\Sigma_2$的素周期为$6$的点的个数，以及这些点的轨道个数。
2. 对黄金均移做同样的处理，使用@thm:symb-trace。
3. 证明在$\Sigma_2$中，周期为$n$的素周期轨道的个数为$\frac1n \sum_{d \mid n} \mu_M(n/d) 2^d$，其中使用莫比乌斯函数$\mu_M$。证明这等于长度为$n$且不是较短词重复的二元项链的个数。
:::

::: exercise exr:symb-not-mixing {level=2}
设
$$ A = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 0 & 0 \\ 1 & 0 & 0 \end{bmatrix} . $$

1. 画出$A$的图像，并证明$A$不可约且非本原。
2. 证明当 $n$ 为奇数时成立 $\operatorname{tr} A^n = 0$，当 $n$ 为偶数时成立 $\operatorname{tr} A^n = 2^{n/2 + 1}$。
3. 证明$\Sigma_A$的平移在拓扑上是遍历的但不是拓扑混合的，通过找到开集$U$和$V$，使得对所有奇数$n$都有$\sigma^n(U) \cap V = \emptyset$。
4. 证明$\sigma^2$将集合$\Sigma_A \cap [0]$映射到自身，并且在该集合上与两个符号的完全移位系统共轭。
:::

::: exercise exr:symb-golden-entropy {level=2}
1. 证明长度为$n$的黄金均值移位中的单词数量满足$W_{n+2} = W_{n+1} + W_n$，通过考察最后一个符号，并推导出$W_n = F_{n+2}$。
2. 使用比奈公式证明$\frac1n \log W_n \to \log \varphi = 0.4812$，正如@thm:symb-growth所述。
3. 设$X$是$\Sigma_2$的子移位，其中每一个$1$后面至少跟着两个$0$。将$X$以合适的字母表表示为$\Sigma_{A'}$，并求其增长速率。
:::

::: exercise exr:symb-tent-third {level=2}
令$T_3(x) = 3x$对应$x \le \frac12$，且$T_3(x) = 3 - 3x$对应$x \ge \frac12$，构成斜率为$3$的帐篷映射，且令$I_0 = [0, \frac13]$和$I_1 = [\frac23, 1]$。

1. 证明轨道始终停留在 $[0, 1]$ 中的点的集合 $\Lambda$ 就是 Cantor 集 $C$。
2. 求$\frac13$、$\frac14$和$\frac34$在$T_3$下的路径，使用$I_0$和$I_1$的符号。
3. 证明轨迹是来自$T_3$到$C$的共轭映射至移位映射在$\Sigma_2$上的映射，并找出具有轨迹$\overline{01}$的点。
:::

::: exercise exr:symb-tent-markov {level=2}
设$T$为帐篷映射，使用点$0, \frac13, \frac12, \frac23, 1$。

1. 证明它们将$T$划分为四个区间，构成一个马尔可夫划分，并求出其转移矩阵$M$。
2. 证明区间长度构成特征值为$2$的特征向量$M$。
3. 计算 $\operatorname{tr} M^n$ 对于 $n = 1, 2, 3$，并与具有 $2^n$ 个点的 $T^n(x) = x$ 进行比较。哪些周期点有多个码，它们分别有哪些码？
:::

::: exercise exr:symb-invariants {level=2}
1. 设$h$是$\Sigma_A$的移位到$\Sigma_{A'}$的共轭。证明$h$将具有$\sigma^n(s) = s$的点映射到具有$\Sigma_{A'}$的点，从而得出$\operatorname{tr} A^n = \operatorname{tr} A'^n$对所有$n$成立。
2. 证明：两个符号上的全移、黄金比例移以及矩阵$B$的移（对应于@eq:symb-matrix-b）彼此不共轭。
3. 证明 $\Sigma_A$ 和 $\Sigma_{A^{\mathsf T}}$ 具有相同数量的周期点。证明将序列反转后，$R(s)_i = s_{-i}$ 是 $A$ 的双边移位到 $A^{\mathsf T}$ 的双边移位逆的共轭。
:::

::: exercise exr:symb-zeta-golden {level=2}
1. 展开$1/(1 - t - t^2)$，即黄金平均移位的黎曼函数，至$t^6$，并将系数与@eq:symb-euler中的数值对比，这些数值来自@thm:symb-trace中的轨道数目。
2. 计算 $\frac{d}{dt} \log \zeta(t)$ 对于 $\zeta(t) = 1/(1 - t - t^2)$，并恢复 $\operatorname{tr} A^n$ 对于 $n \le 5$。
3. 这张地图的zeta函数是$1/(1 - 2t - t^2)$。它有多少个不动点，以及有多少个初等周期为$2$的点？
:::

::: exercise exr:symb-count-compute {level=2 compute=true}
使用`shift`包中的函数`Words`、`Periodic`、`Search`和`Zeta`（@alg:symb-count）。

1. 对于矩阵@exr:symb-not-mixing和矩阵
$$ C = \begin{bmatrix} 1 & 1 & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 1 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{bmatrix} , $$
计算$W_n$和$N_n$，由$n \le 12$的幂次得出，并与`Search`进行对照。
2. 由$W_{n+1}/W_n$估计$C$的佩龙根，并与$\det(tI - C)$的最大根比较。
3. 用`Zeta`计算$1/\det(I - tC)$的系数，并将其与$\exp(\sum N_n t^n/n)$在$t^8$以内进行对比。
:::

::: exercise exr:symb-lean {level=2 lean=true}
在 Lean 中，将黄金均值移位的矩阵定义为类型为`Matrix (Fin 2) (Fin 2) ℕ`的`!![1, 1; 1, 0]`。证明其五次幂的迹为$11$，即@exr:symb-golden-trace的周期为$5$的点的个数。用`pow_succ`展开幂，再用`simp`和`Matrix.trace_fin_two`计算各元素。
:::

::: exercise exr:symb-shift-proof {level=3}
证明@thm:symb-shift的第2部分和第5部分。

1. 证明：$\sigma$将$[w_0 w_1 \ldots w_{n-1}]$映射到$[w_1 \ldots w_{n-1}]$，将$n \ge 2$和$[w_0]$映射到$\Sigma_N$，且每一个$s$恰好有$N$个原像$j s$、$0 \le j < N$。
2. 由此推出，$\sigma$把开集映射为开集。
3. 设$s \ne t$，它们首次在第$n$位不同。证明$d(\sigma^n(s), \sigma^n(t)) \ge 1$。
4. 证明双边移位具有同样的性质，只需将$\sigma^n$换成$n \in \mathbb{Z}$中的任意整数；并证明对单边移位，常数$1$不能换成更大的数。
:::

::: exercise exr:symb-edge-shift {level=3}
设$M$为一个$m \times m$矩阵，元素取自$\{ 0, 1, 2, \ldots \}$，它是图$G$的矩阵，其中从$i$到$j$有$M_{ij}$条边。它的边移位是边的序列$e_0 e_1 \ldots$的集合$X_G$，其中每条边的终点是下一条边的起点。

1. 证明$X_G = \Sigma_{A}$，其中矩阵$A$的元素为$0$和$1$，按边编号。并说明$A_{ef} = 1$何时成立。
2. 证明在$X_G$中具有$\sigma^n(s) = s$的点的个数为$\operatorname{tr} M^n$，推广@thm:symb-trace。
3. 证明 $\det(I - tA) = \det(I - tM)$。（提示：两者都有ζ函数 $X_G$。）
4. 将此方法应用于@sec:symb-markov中猫映射的矩阵$M = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$：求出$5 \times 5$矩阵$A$，并求$\operatorname{tr} A^n$。
:::

::: exercise exr:symb-transitive-proof {level=3}
设$A$是一个由$0$和$1$构成的矩阵，每行每列均含有一个$1$。证明@thm:symb-transitive中的逆命题。

1. 证明每个单符号柱集$[i]$都与$\Sigma_A$相交。
2. 假设$\Sigma_A$的移位是拓扑传递的。把定义应用于$U = [i] \cap \Sigma_A$和$V = [j] \cap \Sigma_A$，推出$A$是不可约的。
3. 假设移位是拓扑混合的。证明对任意$i, j$，存在$n_{ij}$，使得对所有$n \ge n_{ij}$都有$(A^n)_{ij} > 0$，并推出$A$是本原的。
4. 设$A = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$，其中有一行全为$0$。求$\Sigma_A$，并证明它的移位是拓扑混合的，尽管$A$不是不可约的。第1、2部分中哪一步不成立？
:::

::: exercise exr:symb-logistic-proof {level=3}
设$f(x) = 4.1\, x (1 - x)$。这里$\mu < 2 + \sqrt5$，所以@thm:symb-logistic的证明按原样不能用。

1. 求 $a$ 和 $|f'(a)|$，并证明 $|f'| < 1$ 在 $I_0 \cup I_1$ 的部分上成立。
2. 数值验证$|(f^2)'(x)| \ge 1.7$对所有$x \in \Lambda_2$成立。（提示：$(f^2)'(x) = f'(x) f'(f(x))$，且$\Lambda_2$有四个区间。）
3. 推出：$I_w$中满足$w$、长度为$n$的区间，其长度至多为$C \cdot 1.7^{-n/2}$，其中$C$是某个常数。
4. 完成@thm:symb-logistic在$\mu = 4.1$中的证明。
:::

::: exercise exr:symb-morse-source {level=4 source=morse1938}
在论文《符号动力学》[@morse1938]中，莫尔斯和赫德伦用符号序列对负曲率曲面上的测地线编码，然后单独研究这些序列本身。

1. 找出测地线是如何转化为符号序列的，以及什么起着移位的作用。
2. 找出他们对递推序列的定义，以及他们关于莫尔斯序列$0110\,1001\,1001\,0110\ldots$的讨论。证明其轨道闭包不是整个$\Sigma_2$。
3. 找出他们关于非最终周期序列中长度为$n$的块数量的定理。将其与有限型子移位中的计数$W_n$进行比较。
:::

::: exercise exr:symb-bowen-source {level=4 source=bowen1970}
Bowen 和兰兰证明了有限型子移位的ζ函数是有理函数[@bowen1970]。

1. 找出他们关于@thm:symb-zeta的陈述，以及他们所处理的移位类。
2. 他们证明了有些子移位的ζ函数不是有理函数。找出其论证。
3. 证明有限型子移位的数$N_n$满足常系数线性递推，就像@eq:symb-matrix-b中矩阵$B$的$N_n = N_{n-1} + N_{n-3}$那样。再次推出$\zeta$是有理函数。
:::

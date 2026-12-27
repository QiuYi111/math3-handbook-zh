---
title: 答案与解法
---

## 自我检测

::: answer chk:symb-sequences
1. 两个序列只在位置$2$和$3$处不同，所以$d(s, t) = \frac14 + \frac18 = \frac38$。
2. 半径$\frac14$是$2^{-(3-1)}$，所以由@prop:symb-cylinders可知，球包含在柱集$[101]$中。
3. 这个集合是$[00] \cup [11]$，即两个柱集的并，所以是开集。它的补集$[01] \cup [10]$也是开集，所以这个集合也是闭集。
:::

::: answer chk:symb-shift
1. 这八个点是长度为$3$的词$w$的$\overline{w}$。轨道是$\{ \overline{0} \}$、$\{ \overline{1} \}$、$\{ \overline{001}, \overline{010}, \overline{100} \}$和$\{ \overline{011}, \overline{110}, \overline{101} \}$。
2. 原像为 $0\overline{0} = \overline{0}$、$1\overline{0}$ 和 $2\overline{0}$。
3. 序列从$0\,1\,0\,0\,0\,1\,1\,0\,1\,1 \ldots$开始，位置从$0$起数。第一个$11$从位置$5$开始，位于词$01\, 10$之中，所以$k = 5$。
:::

::: answer chk:symb-sft
1. 这个矩阵是$J - I$，对角线上的元素是$0$，其他位置是$1$。它有$\operatorname{tr}(J - I) = 0$，所以没有不动点。
2. $\operatorname{tr} B^3 = 4$，这些点是$\overline{0}$、$\overline{012}$、$\overline{120}$和$\overline{201}$。
3. 这个集合不是闭集：点$0^k 1 1 \overline{0}$都在集合中，却收敛到不在集合中的$\overline{0}$。它也不映到自身，因为$\sigma(1 1 \overline{0}) = 1 \overline{0}$。
:::

::: answer chk:symb-perron
1. 特征值是$2$和$0$，所以$\lambda = 2$。每个词都允许，并且$W_n = 2^n$。
2. 不对。符号$0$可以跟在$0$后面，$1$可以跟在$0$和$1$后面，但$0$从不跟在$1$后面。所以$\Sigma_A$由$\overline{0}$和对每个$k \ge 0$的点$0^k \overline{1}$组成。$[1]$中的点永远不映到$[0]$，并且$A$是可约的。
3. $W_{21} \approx \varphi \cdot 17711 = 28657.0$，事实上 $W_{21} = F_{23} = 28657$。
:::

::: answer chk:symb-logistic
1. $1 - 4/\mu = \frac19$，所以$a = (1 - \frac13)/2 = \frac13$，并且$1 - a = \frac23$。
2. 轨道$\overline{0}$对应不动点$0$，轨道$\overline{1}$对应$I_1$中的不动点$1 - 1/\mu$。
3. 由共轭和@thm:symb-shift可知，有$2^4 = 16$个点满足$f^4(x) = x$。其中$2^2 = 4$个满足$f^2(x) = x$，所以有$12$个点的最小周期是$4$。
:::

::: answer chk:symb-markov
1. 二进表示为$\pi(\overline{01}) = 0.0101\ldots$，即$\frac13$。于是$D(\frac13) = \frac23 = 0.1010\ldots = \pi(\overline{10})$。
2. 不对。帐篷图在$[\frac13, 1]$上不是单调的，该区间包含其峰值$\frac12$，而$T(\frac13) = \frac23$不是其中一点。
3. $M^2$的对角线是$2, 1, 2$，所以$\operatorname{tr} M^2 = 5$。闭合路径给出点$0$的码$\overline{1}$，给出轨道$\{ \frac25, \frac45 \}$的码$\overline{13}$和$\overline{31}$，还给出$\overline{23}$和$\overline{32}$，它们都对应点$\frac23$。所以这五个码命名了满足$T^2(x) = x$的四个点。
:::

::: answer chk:symb-zeta
1. $\Sigma_A$有两个点$\overline{01}$和$\overline{10}$，所以$n$为奇数时$N_n = 0$，$n$为偶数时$N_n = 2$。按定义有$\exp(\sum_k t^{2k}/k) = 1/(1 - t^2)$，以及$\det(I - tA) = 1 - t^2$。
2. 这里$N_n = 3^n$，所以$N_1 = 3$和$N_2 = 9$，最小周期为$2$的点有$9 - 3 = 6$个。
3. 系数是$1, 1, 1$。$B$的移位有一个不动点$\overline{0}$，没有长度为$2$的轨道，因为$N_2 = 1$。所以轨道长度之和只有：空和对应$t^0$，对应$\overline{0}$的和对应$t^1$，以及$\overline{0}$加两次对应$t^2$。
:::

## 练习题

::: solution exr:symb-distance
1. $s = 0101\ldots$和$t$在奇数位不同，所以$d(s, t) = \frac12 + \frac18 + \cdots = \frac23$。序列$t$和$r$在每个位置$i \ge 1$都不同，所以$d(t, r) = 1$。序列$s$和$r$在偶数位$i \ge 2$不同，所以$d(s, r) = \frac14 + \frac1{16} + \cdots = \frac13$。三角不等式$d(t, r) \le d(t, s) + d(s, r)$取等号，另外两个是严格的。
2. $r$和$s$在位置$0$和$1$相同，在位置$2$不同，所以$n = 2$。在位置$2$首次出现差异，得到$\frac14 \le d(s, r) \le \frac12$，而$\frac13$在两者之间。
3. 映射$\beta$是双射，它的逆映射把二进制数字两两成对读出。若$s$和$t$的前$n$个符号相同，则$\beta(s)$和$\beta(t)$的前$2n$个符号相同；反过来，前$2n$个符号相同可推出前$n$个符号相同。由@prop:symb-cylinders可知，$\beta$和$\beta^{-1}$都连续。
:::

::: solution exr:symb-period-three
1. 这些点是八个序列$\overline{w}$，其中$w$是长度为$3$的@chk:symb-shift中的词。
2. $\pi(\overline{0}) = 0$和$\pi(\overline{1}) = 0.111\ldots = 1 \equiv 0$。其余给出$\pi(\overline{001}) = \frac17$、$\pi(\overline{010}) = \frac27$、$\pi(\overline{100}) = \frac47$、$\pi(\overline{011}) = \frac37$、$\pi(\overline{110}) = \frac67$和$\pi(\overline{101}) = \frac57$。这些是@prop:orb-doubling-periodic中形如$\frac{k}{7}$的$2^3 - 1 = 7$个点。只有七个，因为移位的两个不动点都变为$0$。
3. $\Sigma_3$有$27$个点满足$\sigma^3(s) = s$，其中$3$个是不动点。所以最小周期为$3$的点有$24$个，分成$8$个轨道。
:::

::: solution exr:symb-golden-trace
1. $A^2 = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$、$A^4 = \begin{bmatrix} 5 & 3 \\ 3 & 2 \end{bmatrix}$和$A^5 = \begin{bmatrix} 8 & 5 \\ 5 & 3 \end{bmatrix}$，所以$\operatorname{tr} A^5 = 11$。
2. 这些点是长度$5$、不含相邻两个$1$的循环词$w$的$\overline{w}$。它们是$00000$，即含一个$1$的五个词（从$10000$到$00001$），以及含两个$1$的五个词$10100$、$01010$、$00101$、$10010$和$01001$。三个$1$无法放在长度$5$的循环上而不让其中两个相邻。
3. $A$的特征值是$\varphi$和$-1/\varphi$，$A^n$的迹是这两个特征值的$n$次幂之和。取$n = 5$时，$\varphi^5 = 11.0902$和$(-1/\varphi)^5 = -0.0902$。
:::

::: solution exr:symb-prime-six
1. 取$N_d = 2^d$时，$P_6 = N_6 - N_3 - N_2 + N_1 = 64 - 8 - 4 + 2 = 54$，形成$54/6 = 9$个轨道。
2. 取$N_d = \operatorname{tr} A^d$时，卢卡斯数$1, 3, 4, \ldots, 18$，$P_6 = 18 - 4 - 3 + 1 = 12$，形成$2$个轨道。它们是$\overline{000001}$和$\overline{000101}$的轨道，即长度$6$、不含$11$且不是重复的循环词。
3. 每个最小周期为$n$的轨道有$n$个点，所以轨道数是$P_n / n$，而@eq:orb-divisor-sum给出这个公式。轨道$\{ \overline{w}, \overline{\sigma w}, \ldots \}$是词$w$的所有旋转构成的集合，即项链。当且仅当$w$不是较短词的重复时，最小周期为$n$。
:::

::: solution exr:symb-not-mixing
1. 这个图有边$0 \to 1$、$1 \to 0$、$0 \to 2$和$2 \to 0$。每个顶点经过$0$都能到达其他顶点，所以$A$不可约。每条边都连接$0$和$\{ 1, 2 \}$，所以路径在$0$和$\{ 1, 2 \}$之间交替。从$0$出发的奇数长路径终点在$\{ 1, 2 \}$，所以当$n$为奇数时$(A^n)_{00} = 0$，并且$A$的任何幂都不是正矩阵。
2. 由第1部分，闭合路径长度都是偶数。$A^2$有块$2$和$\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$，所以$A^{2k}$有块$2^k$和$2^{k-1} \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$，迹为$2^k + 2^k = 2^{k+1}$。
3. 传递性由@thm:symb-transitive得出。在$\Sigma_A$的每一个点上，符号$0$要么出现在所有偶数位置，要么出现在所有奇数位置。设$U = V = [0] \cap \Sigma_A$。若$s \in U$，则$\sigma^n(s)$对于奇数$n$以$1$或$2$开头，因此$\sigma^n(U) \cap V = \emptyset$。
4. $\Sigma_A \cap [0]$中的一个点可表示为$0\, a_1\, 0\, a_2\, 0 \ldots$，其中$a_k \in \{ 1, 2 \}$，且$\sigma^2$将其映射到$0\, a_2\, 0\, a_3 \ldots$。映射$s \mapsto a_1 a_2 \ldots$将$1, 2$改名为$0, 1$，是到$\Sigma_2$上的同胚，并把$\sigma^2$变成$\sigma$。
:::

::: solution exr:symb-golden-entropy
1. 一个长度为$n + 2$的允许词以$0$或$01$结尾。在第一种情况下，其余部分是任意长度为$n + 1$的允许词；在第二种情况下，其余部分是任意长度为$n$的允许词。因此得$W_{n+2} = W_{n+1} + W_n$，结合$W_1 = 2 = F_3$和$W_2 = 3 = F_4$可得$W_n = F_{n+2}$。
2. 由比奈公式$F_{n+2} = (\varphi^{n+2} - (-1/\varphi)^{n+2})/\sqrt5$，得$\log W_n = (n + 2) \log \varphi - \log \sqrt5 + o(1)$，且$\frac1n \log W_n \to \log \varphi = 0.4812$。
3. 禁止的词是$11$和$101$。取长度为$2$的允许词$00$、$01$、$10$作为符号：当$abc$被允许时，$ab \to bc$也被允许。于是有$00 \to 00$、$00 \to 01$、$01 \to 10$和$10 \to 00$，它们构成@eq:symb-matrix-b的矩阵$B$。因此增长率为$1.4656$，即方程$t^3 - t^2 - 1$的实根。
:::

::: solution exr:symb-tent-third
1. $[0, 1]$中的一个点在$T_3$下保持在$[0, 1]$内，当且仅当它属于$I_0 \cup I_1$。在$I_0$上，映射是$x \mapsto 3x$；在$I_1$上，映射是$x \mapsto 1 - (3x - 2)$。两者都把$x$的三进制数字左移一位，第二种映射还交换数字$0$和$2$。因此，轨道保持在$[0, 1]$内，当且仅当三进制展开中没有数字$1$，即当$x \in C$时。
2. 有$\frac13 \in I_0$、$T_3(\frac13) = 1 \in I_1$和$T_3(1) = 0$，其中一个是固定的，路线是$01\overline{0}$。又有$\frac14 \in I_0$和$T_3(\frac14) = \frac34$，这是$I_1$中的一个不动点，其路线是$0\overline{1}$和$\overline{1}$。
3. @thm:symb-logistic的证明也适用于$c = 3$：逆分支$y \mapsto y/3$和$y \mapsto 1 - y/3$的压缩比为$\frac13$，因此长度为$n$的词对应的区间长度为$3^{-n}$。具有$\overline{01}$的点满足$x \in I_0$和$3 - 9x = x$，所以$x = \frac{3}{10}$，其轨道为$\{ \frac{3}{10}, \frac{9}{10} \}$。
:::

::: solution exr:symb-tent-markov
1. 设$J_1 = [0, \frac13]$、$J_2 = [\frac13, \frac12]$、$J_3 = [\frac12, \frac23]$和$J_4 = [\frac23, 1]$。帐篷映射在每个区间上单调，并把$0, \frac13, \frac12, \frac23, 1$映到$0, \frac23, 1, \frac23, 0$。因此$T(J_1) = T(J_4) = J_1 \cup J_2 \cup J_3$、$T(J_2) = T(J_3) = J_4$，并且
$$ M = \begin{bmatrix} 1 & 1 & 1 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 \\ 1 & 1 & 1 & 0 \end{bmatrix} . $$
2. 取$\ell = (\frac13, \frac16, \frac16, \frac13)$，得$M \ell = (\frac23, \frac13, \frac13, \frac23) = 2 \ell$。
3. 特征多项式是 $t^2 (t - 2)(t + 1)$，因此 $\operatorname{tr} M^n = 2^n + (-1)^n$：$1, 5, 7$ 对 $2, 4, 8$。不动点 $0$ 有一个码 $\overline{1}$，周期点 $\{ \frac25, \frac45 \}$、$\{ \frac29, \frac49, \frac89 \}$ 和 $\{ \frac27, \frac47, \frac67 \}$ 各有一个码，例如 $\overline{24}$、$\overline{124}$ 和 $\overline{134}$。不动点 $\frac23$ 位于 $J_3$ 和 $J_4$ 中，具有 $M_{33} = M_{44} = 0$。它的码是 $\overline{34}$ 和 $\overline{43}$，对于偶数的 $n$ 计算两次，对于奇数的 $n$ 则不计算。
:::

::: solution exr:symb-invariants
1. 若$\sigma^n(s) = s$，则$\sigma^n(h(s)) = h(\sigma^n(s)) = h(s)$，对$h^{-1}$也同样成立。因此，$h$是两个具有$\sigma^n = \mathrm{id}$的点集之间的双射，由@thm:symb-trace得$\operatorname{tr} A^n = \operatorname{tr} A'^n$。
2. 固定点的个数是$2$、$1$和$1$；周期$2$的点的个数是$4$、$3$和$\operatorname{tr} B^2 = 1$。因此，这三个移位两两不共轭。
3. $\operatorname{tr} (A^{\mathsf T})^n = \operatorname{tr} (A^n)^{\mathsf T} = \operatorname{tr} A^n$。双侧序列$s$属于$\Sigma_A$，当且仅当对所有$i$，都有$A_{s_i s_{i+1}} = 1$。当$t = R(s)$时，这变为$(A^{\mathsf T})_{t_{i} t_{i+1}} = A_{s_{-i-1} s_{-i}} = 1$，所以$R$把$\Sigma_A$映到$\Sigma_{A^{\mathsf T}}$上，且$R^{-1} = R$。最后$(R \sigma s)_i = s_{1-i} = (R s)_{i-1} = (\sigma^{-1} R s)_i$，所以$R \circ \sigma = \sigma^{-1} \circ R$。
:::

::: solution exr:symb-zeta-golden
1. $1/(1 - t - t^2) = 1 + t + 2t^2 + 3t^3 + 5t^4 + 8t^5 + 13t^6 + \cdots$。迹$1, 3, 4, 7, 11, 18$给出轨道数$O_1 = O_2 = O_3 = O_4 = 1$和$O_5 = O_6 = 2$。乘积$(1 - t)^{-1} (1 - t^2)^{-1} (1 - t^3)^{-1} (1 - t^4)^{-1} (1 - t^5)^{-2} (1 - t^6)^{-2}$的系数在$t^6$以下相同。例如，$t^4$来自$4 = 1{+}1{+}1{+}1 = 1{+}1{+}2 = 2{+}2 = 1{+}3 = 4$，共有五种方式。
2. $\frac{d}{dt} \log \zeta(t) = \frac{1 + 2t}{1 - t - t^2} = 1 + 3t + 4t^2 + 7t^3 + 11t^4 + \cdots$，$t^{n-1}$的系数是$\operatorname{tr} A^n$。
3. 对数导数是$\frac{2 + 2t}{1 - 2t - t^2} = 2 + 6t + \cdots$，因此$N_1 = 2$和$N_2 = 6$。该映射有$2$个不动点和$4$个最小周期为$2$的点。
:::

::: solution exr:symb-count-compute
1. 对@exr:symb-not-mixing的矩阵，有$W_n = 3, 4, 6, 8, 12, 16, \ldots$和$N_n = 0, 4, 0, 8, 0, 16, \ldots$。对$C$，有$W_n = 4, 7, 13, 24, 44, 81, 149, 274, 504, 927, 1705, 3136$和$N_n = 1, 3, 7, 11, 21, 39, 71, 131, 241, 443, 815, 1499$。`Search`给出相同的数。
2. $W_{12}/W_{11} = 1.8393$。这里$\det(tI - C) = t (t^3 - t^2 - t - 1)$，其最大根是$1.8393$。矩阵$C$为不含$111$的序列编码，以词$00, 01, 10, 11$作为符号。
3. $\det(I - tC) = 1 - t - t^2 - t^3$，其逆的系数是$1, 1, 2, 4, 7, 13, 24, 44, 81$，与精确算术中$\exp(\sum N_n t^n/n)$的系数相同。
:::

::: solution exr:symb-lean
```lean
import Mathlib.LinearAlgebra.Matrix.Trace
import Mathlib.LinearAlgebra.Matrix.Notation

def goldenMean : Matrix (Fin 2) (Fin 2) ℕ := !![1, 1; 1, 0]

theorem goldenMean_trace_pow_five : Matrix.trace (goldenMean ^ 5) = 11 := by
  rw [show (5 : ℕ) = 0 + 1 + 1 + 1 + 1 + 1 from rfl]
  simp only [pow_succ, pow_zero, one_mul]
  simp [goldenMean, Matrix.trace_fin_two]
```

前两行把五次方写成五个矩阵副本的乘积。然后`simp`把`!![...]`记号中的$2 \times 2$个矩阵逐元素相乘，并用`Matrix.trace_fin_two`加上对角线。该文件已与Mathlib核对。
:::

::: solution exr:symb-shift-proof
1. 若$s \in [w_0 \ldots w_{n-1}]$，则$\sigma(s)$以$w_1 \ldots w_{n-1}$开头。反之，$[w_1 \ldots w_{n-1}]$中的点$t$是$\sigma(w_0 t)$，且$w_0 t \in [w_0 \ldots w_{n-1}]$。当$n = 1$时，每个$t$都是$\sigma(w_0 t)$。$s$的原像是序列$j s$，每个符号$j$对应一个。
2. 由@prop:symb-cylinders，每个开集都是若干柱体的并；每个柱体都映到一个柱体或映到$\Sigma_N$上，而这些都是开集。
3. $\sigma^n(s)$ 和 $\sigma^n(t)$ 在位置 $0$ 不同，因此 $d(\sigma^n(s), \sigma^n(t)) \ge 1$。
4. 对双侧移位，设$s \ne t$在位置$n \in \mathbb{Z}$处不同。则$\sigma^n(s)$和$\sigma^n(t)$在位置$0$处不同，它们的距离至少为$1$。对单侧移位，取$s = \overline{0}$和$t = 0^m 1 \overline{0}$，且$m \ge 1$。距离$d(\sigma^n(s), \sigma^n(t))$在$n \le m$时为$2^{n - m} \le 1$，之后为$0$。因此，没有大于$1$的常数对所有数对都适用。
:::

::: solution exr:symb-edge-shift
1. 边是符号，当边$e$的终点是边$f$的起点时，$A_{ef} = 1$。于是，$\Sigma_A$中的序列就是由边组成的游走。
2. 满足$\sigma^n(s) = s$的点是一条由$n$条边组成的闭游走，而$(M^n)_{ii}$计算以$i$为起点、由$n$条边组成的闭游走数，平行边分别计数。总和为$\operatorname{tr} M^n$。
3. 由第2部分和@thm:symb-trace，对所有$n$都有$\operatorname{tr} A^n = \operatorname{tr} M^n$。由@eq:symb-zeta-det得$\det(I - tA) = 1/\zeta(t)$。@thm:symb-zeta的证明只用到各次幂的迹，所以对非负整数矩阵$M$也给出$\det(I - tM) = 1/\zeta(t)$。两者都是幂级数等式，且两个行列式都是多项式。
4. 设$a, b$为位于$1$的两个环，$c$为边$1 \to 2$，$d$为边$2 \to 1$，$e$为位于$2$的环。可能接在$a$、$b$或$d$之后的边是$a, b, c$，可能接在$c$或$e$之后的边是$d, e$。所以
$$ A = \begin{bmatrix} 1 & 1 & 1 & 0 & 0 \\ 1 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 \\ 1 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 \end{bmatrix} , $$
以及 $\operatorname{tr} A^n = \operatorname{tr} M^n = \lambda^n + \lambda^{-n}$与$\lambda = \varphi^2$。
:::

::: solution exr:symb-transitive-proof
1. 第$i$行含有一个$1$，所以$j$中的某些符号可以接在$i$之后；第$j$行含有一个$1$，依此类推。由此得到$\Sigma_A$中以$i$开头的一个点。
2. 由第1部分，集合$U$和$V$是开集且非空。若$s \in U$且$\sigma^n(s) \in V$，则$s_0 s_1 \ldots s_n$是从$i$到$j$的游走。因此，从每个顶点都能走到每个顶点，所以$A$不可约。
3. 对$[i] \cap \Sigma_A$和$[j] \cap \Sigma_A$应用混合性：对每个$n \ge n_{ij}$，都存在从$i$到$j$的游走，所以$(A^n)_{ij} > 0$。取$m = \max_{i,j} n_{ij}$，得$A^m > 0$。
4. 符号$1$后不能接任何符号，所以$\Sigma_A = \{ \overline{0} \}$。单点空间的唯一非空开集是$\Sigma_A$，其移位是混合的。矩阵不可约，因为从$1$到$0$没有路径。第1部分不成立：$[1] \cap \Sigma_A$为空，因此第2部分不能用于$j = 1$。
:::

::: solution exr:symb-logistic-proof
1. $a = (1 - \sqrt{1 - 4/4.1})/2 = 0.4219$，以及$|f'(a)| = \sqrt{4.1^2 - 4 \cdot 4.1} = \sqrt{0.41} = 0.640$。因此$|f'| < 1$靠近内端$a$和$1 - a$。
2. 每个区间$I_w$（$w$的长度为$2$）都是$g_{w_0}(g_{w_1}([0, 1]))$。在$20001$个点$x = g_{w_0}(g_{w_1}(y))$处计算$|f'(x) f'(f(x))|$，其中$y$在$[0, 1]$中均匀分布，得到四个区间上的最小值$1.733$。与$(f^2)''$的大小相比，网格足够细，因此在整个区间上的最小值保持在$1.7$以上。
3. 设$w$的长度为$n$，且设$x, y \in I_w$。对于$k \le n - 2$，点$f^k(x)$和$f^k(y)$位于$\Lambda_2$的一个区间内，因此在这些步长上，沿两个轨道都满足$|(f^2)'| \ge 1.7$。由链式法则，在$I_w$上得到$|(f^{n-1})'| \ge 0.64 \cdot 1.7^{(n-2)/2}$，其中包含一个剩余单步的因子$0.64$。中值定理给出$|I_w| \le C \cdot 1.7^{-n/2}$，其中$C = a \cdot 1.7 / 0.64$。
4. @thm:symb-logistic的证明在@eq:symb-length处用第3部分的界代替：嵌套区间收缩为点，$S$是同胚，且$\Lambda$不含任何区间。
:::

::: solution exr:symb-morse-source
1. 兰兰和赫德伦将曲面切成若干小块，记录测地线依次穿过的各块或各边。沿测地线移动到下一个穿越点，就是序列的平移。
2. 一个序列是回复的，如果其中出现的每个块都会在某个有界距离之内再次出现。Morse序列是回复的，但不是周期的。它的轨道闭包不是$\Sigma_2$：该序列由块$01$和$10$构成，不含块$000$，因此开集$[000]$与轨道闭包不相交。
3. 该定理指出：若一个序列的不同$n$-块至多有$n$个（对某个$n$而言），则它是最终周期的。因此，一个不是最终周期的序列，对每个$n$都有至少$n + 1$个长度为$n$的块。若有限型子移位的矩阵不可约且$\lambda > 1$，则其计数$W_n$的增长如同$\lambda^n$，远快于$n + 1$。
:::

::: solution exr:symb-bowen-source
1. Bowen与兰兰研究移位在闭不变子集上的限制，并证明了：对于矩阵为$A$的有限型子移位，有$\zeta = 1/\det(I - tA)$。
2. 他们用的是计数论证。他们证明：子移位的zeta函数可以取不可数多个值，而有理系数的有理函数只有可数多个。因此，有些子移位的zeta函数不是有理函数。
3. 由凯莱-哈密顿定理，$A^N = c_1 A^{N-1} + \cdots + c_N I$，其中$\det(tI - A) = t^N - c_1 t^{N-1} - \cdots - c_N$。两边乘以$A^{n-N}$并取迹，得$N_n = c_1 N_{n-1} + \cdots + c_N N_{n-N}$，对$n > N$成立。当$B$时，这等于$N_n = N_{n-1} + N_{n-3}$。于是$q(t) \sum_n N_n t^{n-1}$是关于$q(t) = 1 - c_1 t - \cdots - c_N t^N$的多项式。因此$\frac{d}{dt} \log \zeta$是有理函数。要证$\zeta$本身是有理函数，还需用到@thm:symb-zeta证明中的特征值。
:::

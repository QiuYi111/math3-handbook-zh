---
title: 答案与解法
---

## 自我检测

::: answer chk:fab-additive
1. 设映射 $\mathbb{Z}^2 \to \mathbb{Z}/4 \times \mathbb{Z}/6$、$(a, b) \mapsto (a \bmod 4, b \bmod 6)$是满射，其核为 $4\mathbb{Z} \times 6\mathbb{Z}$，由关系 $(4, 0)$ 和 $(0, 6)$ 生成。
2. $T(\mathbb{Z}^2 \times \mathbb{Z}/6) = \{0\} \times \{0\} \times \mathbb{Z}/6$，$T(\mathbb{R}^\times) = \{1, -1\}$，因为 $x^n = 1$ 与 $n \geq 1$ 推出 $|x| = 1$。
3. $n(1, 1) = (n, n \bmod 2)$ 的第一坐标是 $n \neq 0$，其中 $n \neq 0$。所以 $(1, 1)$ 的阶是无限的。元素 $2(1, 1) = (2, 0)$ 同理也有无限阶。
:::

::: answer chk:fab-free
1. 行列式是 $3 \cdot 7 - 5 \cdot 4 = 1$，所以由 @prop:fab-unimodular 可知各行构成一组基。逆矩阵是 $\begin{pmatrix} 7 & -5 \\ -4 & 3 \end{pmatrix}$，它的第一行给出 $(1, 0) = 7(3, 5) - 5(4, 7)$。
2. 有 $n \geq 1$ 个元素的基对应的群同构于 $\mathbb{Z}^n$，它是无限的；空基对应的群是平凡群。群 $\mathbb{Z}/3$ 是有限而非平凡的。
3. $H$ 中所有元素的最后一个坐标取遍 $\mathbb{Z}$，因为 $(1, 1) \in H$。所以 $d = 1$，且 $h = (1, 1)$。最后一个坐标为 $0$ 的 $H$ 中元素，就是 $(x, 0)$ 中 $x$ 为偶数的那些元素，其基为 $(2, 0)$。所以 $(2, 0), (1, 1)$ 是 $H$ 的一组基。
:::

::: answer chk:fab-smith
1. 第2行减去第1行的3倍，得到 $\begin{pmatrix} 2 & 4 \\ 0 & -4 \end{pmatrix}$。第2列减去第1列的2倍，得到 $\operatorname{diag}(2, -4)$；将第2行乘以 $-1$，得到 $\operatorname{diag}(2, 4)$。余子式给出 $\Delta_1 = 2$ 和 $\Delta_2 = 8$，所以 $d_2 = 4$。
2. 各元素有 $\gcd$ $1$，所以 Smith 标准形为 $\begin{pmatrix} 1 & 0 & 0 \end{pmatrix}$。步骤如下：$(6, 10, 15) \to (6, 4, 15) \to (2, 4, 15) \to (2, 0, 15) \to (2, 0, 1) \to (1, 0, 2) \to (1, 0, 0)$。
3. 如果 $\det A = \pm 1$，则由 @prop:fab-smith-minors 得 $d_1 \cdots d_n = \Delta_n(A) = 1$，所以每个 $d_i = 1$。
:::

::: answer chk:fab-structure
1. $\Delta_1 = 3$，$\Delta_2 = |9 - 36| = 27$，所以 Smith 标准形为 $\operatorname{diag}(3, 9)$，该群为 $\mathbb{Z}/3 \times \mathbb{Z}/9$。
2. 第三个关系给出 $z = -x - y$，因此 $x$ 和 $y$ 在关系 $2x = 0$ 和 $3y = 0$ 下生成该群。该群为 $\mathbb{Z}/2 \times \mathbb{Z}/3 \cong \mathbb{Z}/6$。以 $(2, 0, 0)$、$(0, 3, 0)$、$(1, 1, 1)$ 为行的关系矩阵，其 Smith 标准形为 $\operatorname{diag}(1, 1, 6)$。
3. 由 @prop:fab-index-det 得 $|\det A| = 144$ 个元素。该群是 $\mathbb{Z}/2 \times \mathbb{Z}/6 \times \mathbb{Z}/12$。
:::

::: answer chk:fab-elementary-divisors
1. $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$，$\mathbb{Z}/18 \cong \mathbb{Z}/2 \times \mathbb{Z}/9$，所以初等因子是 $2, 4, 3, 9$。两列分别是 $2 \cdot 3$ 和 $4 \cdot 9$，所以不变因子是 $6, 36$。
2. 有$p(5) = 7$：$\mathbb{Z}/32$，$\mathbb{Z}/16 \times \mathbb{Z}/2$，$\mathbb{Z}/8 \times \mathbb{Z}/4$，$\mathbb{Z}/8 \times (\mathbb{Z}/2)^2$，$(\mathbb{Z}/4)^2 \times \mathbb{Z}/2$，$\mathbb{Z}/4 \times (\mathbb{Z}/2)^3$和$(\mathbb{Z}/2)^5$。
3. 兰兰、本和小金都有初等因数$2, 4, 3, 5$，因此三者同构，其不变因子为$2, 60$。
:::

::: answer chk:fab-applications
1. 指数是$\operatorname{lcm}(4, 6, 10) = 60$，$(1, 1, 1)$的阶为60。
2. $2$ 的阶整除 $10$。因为 $2^2 = 4$ 和 $2^5 = 32 \equiv 10$ 模11都不等于 $1$，所以阶是 $10$。
3. $U(45) \cong U(9) \times U(5) \cong \mathbb{Z}/6 \times \mathbb{Z}/4 \cong \mathbb{Z}/2 \times \mathbb{Z}/12$，它不是循环群。$U(50) \cong U(2) \times U(25) \cong \mathbb{Z}/20$ 是循环群，因为 $50 = 2 \cdot 5^2$。
:::

## 练习题

::: solution exr:fab-order-36
因为 $36 = 2^2 \cdot 3^2$，共有 $p(2) \, p(2) = 4$ 个群：

| 初等因数 | 不变因子 |
| --- | --- |
| $4, 9$ | $36$ |
| $2, 2, 9$ | $2, 18$ |
| $4, 3, 3$ | $3, 12$ |
| $2, 2, 3, 3$ | $6, 6$ |
:::

::: solution exr:fab-which-iso
$\mathbb{Z}/6 \times \mathbb{Z}/12$ 的初等因子为 $2, 4, 3, 3$；$\mathbb{Z}/2 \times \mathbb{Z}/36$ 的为 $2, 4, 9$；$\mathbb{Z}/4 \times \mathbb{Z}/18$ 的为 $4, 2, 9$；$\mathbb{Z}/3 \times \mathbb{Z}/24$ 的为 $3, 8, 3$。只有 $\mathbb{Z}/2 \times \mathbb{Z}/36$ 和 $\mathbb{Z}/4 \times \mathbb{Z}/18$ 同构。两者的不变因子都是 $2, 36$。
:::

::: solution exr:fab-convert
1. $2$ 保留，$6 = 2 \cdot 3$ 和 $60 = 4 \cdot 3 \cdot 5$。初等因子为 $2, 2, 4, 3, 3, 5$。
2. 素数2对应的行为$2, 4$，3对应的行为$3, 9$，5对应的行为$5$，都向右推移。各列给出 $2 \cdot 3 = 6$ 和 $4 \cdot 9 \cdot 5 = 180$。不变因子为 $6, 180$ 和 $6 \cdot 180 = 1080 = 2 \cdot 4 \cdot 3 \cdot 9 \cdot 5$。
:::

::: solution exr:fab-smith-two
第2行减去第1行，得到 $(4, 6)$ 和 $(2, -2)$。交换两行，再从第2行减去新第1行的2倍：得到 $(2, -2)$ 和 $(0, 10)$。第2列加上第1列：得到 $(2, 0)$ 和 $(0, 10)$。所以 $D = \operatorname{diag}(2, 10)$。余子式给出 $\Delta_1 = 2$ 和 $\Delta_2 = |16 - 36| = 20 = 2 \cdot 10$。该群是 $\mathbb{Z}/2 \times \mathbb{Z}/10$，阶为20。
:::

::: solution exr:fab-torsion-examples
1. $\{0\} \times \mathbb{Z}/4 \times \mathbb{Z}/6$.
2. $\{1, -1\}$.
3. $\mathbb{C}^\times$的扭点子群是所有单位根组成的集合 $e^{2\pi i k/n}$。阶整除4的元素是 $1, i, -1, -i$。
:::

::: solution exr:fab-primitive-root
模11时，$2$ 的阶整除10，而 $2^2 = 4$ 和 $2^5 \equiv 10$ 都不等于 $1$，所以阶是10。模13时，阶整除12，而 $2^4 = 16 \equiv 3$ 和 $2^6 = 64 \equiv 12$ 都不等于 $1$，所以阶是12。模7时，$2^3 = 8 \equiv 1$，所以阶是3。模17时，$3^8 \equiv 16 \equiv -1$，所以 $3$ 的阶是16，是原根。数 $2$ 不是原根，因为 $2^8 = 256 \equiv 1$。
:::

::: solution exr:fab-count
$1000 = 2^3 \cdot 5^3$给出$p(3)^2 = 9$。$360 = 2^3 \cdot 3^2 \cdot 5$给出$p(3) \, p(2) \, p(1) = 3 \cdot 2 \cdot 1 = 6$。$p^2 q^3$给出$p(2) \, p(3) = 2 \cdot 3 = 6$。
:::

::: solution exr:fab-smith-three
交换第1行和第3行，把主元 $2$ 放到位置 $(1, 1)$：各行依次为 $(2, 6, 10)$、$(4, 8, 6)$、$(6, 4, 2)$。从第2行减去第1行的2倍，从第3行减去第1行的3倍，再用列消去第一行：剩下的是 $\begin{pmatrix} -4 & -14 \\ -14 & -28 \end{pmatrix}$。把两行都变号：$\begin{pmatrix} 4 & 14 \\ 14 & 28 \end{pmatrix}$。第2列减去第1列的3倍，得到 $\begin{pmatrix} 4 & 2 \\ 14 & -14 \end{pmatrix}$。交换两列，然后第2列减去第1列的2倍、第2行加上第1行的7倍，得到 $\operatorname{diag}(2, 42)$。所以 $D = \operatorname{diag}(2, 2, 42)$，且 $\mathbb{Z}^3 / R(A) \cong \mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/42$。它的阶是 $168 = \det A$。
:::

::: solution exr:fab-z3-quotient
第2列、第3列各减去第1列，再从第3列减去第2列：$\operatorname{diag}(2, 4, 6)$。它不是 Smith 标准形，因为 $4 \nmid 6$。由 @thm:sdp-crt 得 $\mathbb{Z}/4 \times \mathbb{Z}/6 \cong \mathbb{Z}/4 \times \mathbb{Z}/2 \times \mathbb{Z}/3 \cong \mathbb{Z}/2 \times \mathbb{Z}/12$。所以不变因子是 $2, 2, 12$，初等因子是 $2, 2, 4, 3$。阶为 $48 = 2 \cdot 4 \cdot 6$。$L$ 的元素是 $(2a, 2a + 4b, 2a + 4b + 6c)$。当 $a = 0$、$k = 4b$、$4b + 6c = 0$ 时，倍数 $k(0, 1, 0)$ 属于 $L$，也就是 $k$ 同时是4和6的倍数时。所以 $(0, 1, 0)$ 的陪集阶为12，即指数。
:::

::: solution exr:fab-units-small
由 @cor:sdp-units-crt 和 @prop:fab-units-structure 得：$U(15) \cong U(3) \times U(5) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$；$U(16) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$；$U(20) \cong U(4) \times U(5) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$；$U(24) \cong U(8) \times U(3) \cong (\mathbb{Z}/2)^3$。前三个同构。最后一个不同构，因为它的所有元素阶都不超过2。
:::

::: solution exr:fab-index-triangular
给定 $(x, y)$，用 $0 \leq y' < c$ 除 $y = qc + y'$，再减去 $q(b, c)$：结果的第二坐标是 $y'$。然后用 $a$ 除第一坐标，再减去 $(a, 0)$ 的倍数，得到 $(x', y')$，其中 $0 \leq x' < a$。为证唯一性，假设两个这样的点之差是 $u(a, 0) + v(b, c)$。它们的第二坐标之差为 $vc$，且 $|vc| < c$，所以 $v = 0$。第一坐标之差为 $ua$，且 $|ua| < a$，所以 $u = 0$。因此这 $ac$ 个点是各陪集的代表元，且 $[\mathbb{Z}^2 : L] = ac$。
:::

::: solution exr:fab-q-not-fg
设 $q_1, \dots, q_n$ 是分数，$N$ 是公分母。各 $q_i$ 的任意整数组合都是形如 $m/N$ 的分数。分数 $1/(2N)$ 不是这种形式，所以 $q_i$ 不能生成 $\mathbb{Q}$。
:::

::: solution exr:fab-q-not-free
1. 把 $a = r/s$ 和 $b = t/u$ 写成 $r, t \neq 0$。则 $(ts) a - (ru) b = tr - rt = 0$，且 $ts \neq 0$。
2. $\mathbb{Q}$ 无挠，因为 $n q = 0$ 与 $n \neq 0$ 相乘得 $q = 0$。由第1部分，基至多有一个元素，所以自由的 $\mathbb{Q}$ 会是循环群，从而是有限生成群，这与 @exr:fab-q-not-fg 矛盾。@cor:fab-torsion-free 只适用于有限生成群。
:::

::: solution exr:fab-exponent-small
$\mathbb{Z}/4 \times \mathbb{Z}/6$ 的指数是12，$(1, 1)$ 的阶是12。$U(21) \cong U(3) \times U(7) \cong \mathbb{Z}/2 \times \mathbb{Z}/6$ 的指数是6，$2$ 模21的阶是6。$S_4$ 中元素的阶是 $1, 2, 3$ 和 $4$，所以指数是12，但没有阶为12的元素。前两个群是阿贝尔群，这是 @prop:fab-exponent-element 所要求的。
:::

::: solution exr:fab-smith-compute
Smith 标准形是 $D = \begin{pmatrix} 2 & 0 & 0 & 0 \\ 0 & 2 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix}$，`Structure` 返回秩2和不变因子 $2, 2$。所以 $\mathbb{Z}^4 / R(A) \cong \mathbb{Z}^2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$。矩阵 $P$ 和 $Q$ 取决于算法的选择；程序检查 $PAQ = D$ 和 $\det P, \det Q = \pm 1$。$A$ 的第三行是前两行之和，所以各行张成秩为2的子群，且 $\Delta_3(A) = 0$。这就推出 $d_3 = 0$。
:::

::: solution exr:fab-rank-matrices
1. 把向量 $\varphi(e_1), \dots, \varphi(e_m)$ 作为 $B$ 的各行，把向量 $\varphi^{-1}(e_1), \dots, \varphi^{-1}(e_n)$ 作为 $C$ 的各行。从 $\mathbb{Z}^m$ 出发的同态由 $e_i$ 的像决定，所以 $\varphi(x) = xB$ 且 $\varphi^{-1}(y) = yC$。
2. 对一切 $x$，有 $x = \varphi^{-1}(\varphi(x)) = xBC$，所以 $BC = I_m$，同理 $CB = I_n$。
3. 在$\mathbb{Q}$上，乘积的秩至多等于每个因子的秩，一个$m \times n$矩阵的秩至多为$\min(m, n)$。由$BC = I_m$得$m \leq \min(m, n)$，所以$m \leq n$。由$CB = I_n$得$n \leq m$。
:::

::: solution exr:fab-full-rank
1. 由@thm:fab-subgroup-free可知，$H$有一个由$k \leq n$个向量构成的基。设$A$为由这些行构成的$k \times n$矩阵，设$PAQ = D$为其Smith标准形。由@lem:fab-change-presentation的证明可知，$H = R(A) = R(D) Q^{-1}$。$D$的行是$d_1 e_1, \dots, d_k e_k$，因此向量$d_i e_i Q^{-1}$张成$H$。令$f_i = e_i Q^{-1}$，即$Q^{-1}$的行，这些行构成$\mathbb{Z}^n$的一个基，由@prop:fab-unimodular可知。$d_i$并非$0$，因为$k$个向量$d_i f_i$张成一个秩为$k$的群。
2. 在$f_1, \dots, f_n$这组基下，商群为$\mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_k \times \mathbb{Z}^{n-k}$，它有限当且仅当$k = n$。
:::

::: solution exr:fab-subgroups-all-orders
把$G$写成群的乘积$\mathbb{Z}/p_i^{a_i}$。那么$m = \prod_i p_i^{b_i}$，其中指数$b_i$可取为满足$0 \leq b_i \leq a_i$，因为每个素数在$m$中的幂不超过它在$|G|$中的幂。循环群$\mathbb{Z}/p_i^{a_i}$有阶为$p_i^{b_i}$的子群$\langle p_i^{a_i - b_i} \rangle$，这些子群的乘积的阶为$m$。阶为 12 的群$A_4$没有阶为 6 的子群（@exr:alt-a4-no-six）。
:::

::: solution exr:fab-exponent-element
1. 由$mn(g + h) = n(mg) + m(nh) = 0$得，当$r$的$g + h$阶整除$mn$。由$r(g + h) = 0$得$rg = -rh \in \langle g \rangle \cap \langle h \rangle$；该子群的阶同时整除$m$和$n$，所以它是$\{0\}$。因此$rg = 0$且$rh = 0$，又有$m \mid r$和$n \mid r$。由于$\gcd(m, n) = 1$，故$mn \mid r$。
2. 指数是各元素阶的最小公倍数，所以存在元素$g$，它的阶$p_i^{a_i} s$能被$p_i^{a_i}$整除。于是由@prop:grp-order-of-power，$s g$的阶恰为$p_i^{a_i}$。
3. 第二部分的元素具有两两互素的阶。由第1部分，重复应用$k - 1$次，其和的阶为$p_1^{a_1} \cdots p_k^{a_k} = e$。
:::

::: solution exr:fab-units-two
1. 对$j = 0$，有$5 = 1 + 4$。若$5^{2^j} = 1 + 2^{j+2} u$且$u$为奇数，则
$$ 5^{2^{j+1}} = 1 + 2^{j+3} u + 2^{2j+4} u^2 \equiv 1 + 2^{j+3} u \pmod{2^{j+4}} , $$
因为$2j + 4 \geq j + 4$。由于$u$是奇数，$2^{j+3} u \equiv 2^{j+3} \pmod{2^{j+4}}$。
2. 取$j = k - 2$，第 1 部分给出$5^{2^{k-2}} \equiv 1 \pmod{2^k}$。取$j = k - 3$，得到$5^{2^{k-3}} \equiv 1 + 2^{k-1} \not\equiv 1 \pmod{2^k}$。所以阶是$2^{k-2}$。
3. 在$\mathbb{Z}/2 \times \mathbb{Z}/2^{k-2}$中，阶为2的元素是$(1, 0)$、$(0, 2^{k-3})$和$(1, 2^{k-3})$。它们分别是$-1$、$5^{2^{k-3}} \equiv 2^{k-1} + 1$和$-(2^{k-1} + 1) \equiv 2^{k-1} - 1$模$2^k$。
:::

::: solution exr:fab-uniqueness-direct
由@thm:fab-uniqueness取$j = 1$，得$|G[p]| = p^{c_1}$，其中$c_1$是满足$a_i \geq 1$的$a_i$的个数，也就是$p$的幂形式的初等因子个数。群$\mathbb{Z}/2 \times \mathbb{Z}/8$有$|G[2]| = 4$，而$\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/4$有$|G[2]| = 8$，所以它们不同构。两者$\mathbb{Z}/2 \times \mathbb{Z}/8$和$\mathbb{Z}/4 \times \mathbb{Z}/4$都有$|G[2]| = 4$。但前者$|G[4]| = 2 \cdot 4 = 8$，后者$4 \cdot 4 = 16$。
:::

::: solution exr:fab-smith-1861
1. 令$y = Q^{-1} x$。它是整数向量，当且仅当$x$是整数向量。于是$Ax = b$化为$D y = Pb$，即对每个$i$有$d_i y_i = (Pb)_i$。由于$\det A \neq 0$，所有$d_i \neq 0$。因此，存在整数解，当且仅当对每个$i$有$d_i \mid (Pb)_i$。
2. 设 $N = |\det A|$。该系统有整数解当且仅当 $b$位于由列向量张成的子群 $A\mathbb{Z}^n$中。由 @prop:adjugate、$A \operatorname{adj} A = (\det A) I$可知，故有 $N \mathbb{Z}^n \subseteq A \mathbb{Z}^n$。$b$中带有 $0 \leq b_i < N$的部分表示 $N^n$关于 $N\mathbb{Z}^n$的陪集，而其中属于 $A\mathbb{Z}^n$的部分则表示位于 $A\mathbb{Z}^n$内部的陪集。其个数为 $[A\mathbb{Z}^n : N\mathbb{Z}^n] = N^n / N = N^{n-1}$，由 @prop:fab-index-det应用于 $A$的转置得到。
3. 第一个方程得到$x = 3 - 2y$，第二个方程变为$18 - 4y = 10$，因此得到$y = 2$和$x = -1$。在第二个方程组中，$2x + 4y$是偶数，不能是$1$。
:::

::: solution exr:fab-basis-theorem
1. 若$G = \langle g \rangle + K$，且$\langle g \rangle \cap K = \{0\}$，则由@thm:sdp-internal-direct得$G \cong \langle g \rangle \times K$。群$K$更小，所以由归纳法，它是循环群的乘积；$G$也一样。
2. 取$x \notin \langle g \rangle$，并令$k \geq 1$是使$p^k x \in \langle g \rangle$成立的最小正整数；这样的k存在，因为$x$的阶是$p$的幂。令$h = p^{k-1} x$。若$p \nmid c$，则$cg$的阶为$p^a$，于是$ph = cg$的阶为$p^a$，而$h$的阶为$p^{a+1}$，这与$g$的最小性矛盾。
3. $p h' = ph - cg = 0$，且由$h \notin \langle g \rangle$得$h' \notin \langle g \rangle$。所以$\langle h' \rangle$的阶为$p$，并且与$\langle g \rangle$仅交于$0$。如果$p^{a-1} g \in \langle h' \rangle$，它会落在$\langle g \rangle \cap \langle h' \rangle = \{0\}$中，这是错误的。所以$g + \langle h' \rangle$在$\bar G = G / \langle h' \rangle$中的阶为$p^a$，这是最大可能值。由归纳法，$\bar G = \langle \bar g \rangle + \bar K$，其中$\langle \bar g \rangle \cap \bar K = \{0\}$。令$K$为$\bar K$在$G$中的原像。那么$\langle g \rangle + K = G$。如果$mg \in K$，那么$m \bar g \in \bar K \cap \langle \bar g \rangle$，所以$m \bar g = 0$，所以$p^a \mid m$，且$mg = 0$。所以$\langle g \rangle \cap K = \{0\}$。
:::

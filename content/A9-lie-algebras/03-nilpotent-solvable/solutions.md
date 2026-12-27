---
title: 答案与解法
---

## 自我检测

::: answer chk:nsol-opening
1. 已知$a = E_{11} + E_{23}$和$b = E_{12} + E_{33}$，则$ab = E_{12} + E_{23}$和$ba = E_{13}$。所以$[a, b] = E_{12} - E_{13} + E_{23}$，对角线为$0$。
2. $[N_1, N_2] \subseteq N_3 = kE_{14}$，且$[E_{12}, E_{24}] = E_{14}$。所以$[N_1, N_2] = kE_{14}$，基为$E_{14}$。
3. 是。对$b \in \mathfrak{b}_3$，有$bE_{13} = b_{11}E_{13}$和$E_{13}b = b_{33}E_{13}$，所以$[b, E_{13}] = (b_{11} - b_{33})E_{13}$。
:::

::: answer chk:nsol-solvable
1. 直线$kx$不是理想，因为$[y, x] = -y \notin kx$。直线$ky$是理想，因为$[x, y] = y$且$[y, y] = 0$。
2. 第1部分，因为理想是子代数。
3. 这两个代数都是可解的，所以$\operatorname{Rad} \mathfrak{b}_2 = \mathfrak{b}_2$和$\operatorname{Rad} \mathfrak{n}_3 = \mathfrak{n}_3$。
:::

::: answer chk:nsol-nilpotent
1. $L^1 = ky$和$L^2 = [L, ky] = ky$，因为$[x, y] = y$。该列停在$ky$，所以$L$不是幂零的。
2. 特征不等于$2$时不是。此时$[E_{11} - E_{22}, E_{12}] = 2E_{12}$，所以$(\operatorname{ad}(E_{11} - E_{22}))^j E_{12} = 2^j E_{12} \ne 0$对所有$j$成立。在特征$2$下，$E_{11} - E_{22} = E_{11} + E_{22}$，所以$\operatorname{ad}(E_{11} - E_{22}) = 0$，该元素是 ad-幂零的。
3. 单位矩阵$I$，或任意非零数量矩阵：$\operatorname{ad} I = 0$，但$I^j = I \ne 0$。
:::

::: answer chk:nsol-engel
1. 不。$[E_{12}, E_{23}] = E_{13}$不在该线性空间中。
2. 由@cor:nsol-strict-triangular，在适当基下$L \subseteq \mathfrak{n}_2$，且$\dim \mathfrak{n}_2 = 1$。
3. 是。$\mathfrak{n}_3^2 = [\mathfrak{n}_3, [\mathfrak{n}_3, \mathfrak{n}_3]] = 0$，所以$(\operatorname{ad} x)^2 y = [x, [x, y]] = 0$对所有$x$和$y$成立。
:::

::: answer chk:nsol-lie
1. $e_1$的非零倍数。若$v = (v_1, v_2)$是$E_{12}$的特征向量，则$E_{12}v = v_2 e_1$是$v$的倍数，因而$v_2 = 0$。$\mathfrak{b}_2$中每个元素都把$e_1$映射为$e_1$的倍数。
2. $U$在$a$和$x$下不变，所以$[a, x]|_U$是$a|_U$与$x|_U$的交换子。交换子的迹是$0$。
3. 不。$[\mathfrak{gl}_2, \mathfrak{gl}_2] = \mathfrak{sl}_2$，它不是可解的，所以也不是幂零的。该推论要求$L$可解，而$\mathfrak{gl}_2$不可解。
:::

::: answer chk:nsol-limits
1. 取$x = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$和$y = \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}$。则$yx = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$和$xy = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$，所以$[y, x] = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$，在模$x$意义下等于$2$。
2. 不。公共特征向量必须是$J$的特征向量，而$J$在$\mathbb{R}^2$中没有特征向量。
3. $(e + f)^2 = I$，所以$e + f$不是幂零的。它的特征值是$1$和$-1$，因此与$h$共轭，而$\operatorname{ad}(e + f)$的特征值是$2, 0, -2$。所以它不是 ad-幂零的。
:::

::: answer chk:nsol-low-dimension
1. 第4题中，取$\mu = 1$。此时$\operatorname{ad} x$在$D$上是恒等映射。
2. $Z(L_\mu) = 0$。若$u = ax + by + cz$在中心，则$[x, u] = by + \mu cz = 0$给出$b = c = 0$，$[u, y] = ay = 0$给出$a = 0$。
3. 阿贝尔代数和海森堡代数。其余代数的下中央列停于$[L, L] \ne 0$。
:::

::: answer chk:nsol-semisimple
1. 不。$L_\mu$可解，因为$[L_\mu, L_\mu]$是阿贝尔的。所以$\operatorname{Rad} L_\mu = L_\mu$。
2. $\operatorname{Rad} L = \mathbb{C}z$。直线$\mathbb{C}z$是阿贝尔理想，$\operatorname{Rad} L$在$L/\mathbb{C}z \cong \mathfrak{sl}_2$中的像是可解理想，所以它是$0$。
3. $Z(L)$是$L$的阿贝尔理想，所以由@prop:nsol-no-abelian得$0$。
:::

::: solution exr:nsol-derived-b3
代数$\mathfrak{b}_3$的基是$E_{11}, E_{22}, E_{33}, E_{12}, E_{13}, E_{23}$。每个括号的对角部分都是$0$，所以$\mathfrak{b}_3^{(1)} \subseteq \mathfrak{n}_3$。又有$[E_{11}, E_{12}] = E_{12}$、$[E_{11}, E_{13}] = E_{13}$和$[E_{22}, E_{23}] = E_{23}$，所以$\mathfrak{b}_3^{(1)} = \mathfrak{n}_3$，基为$E_{12}, E_{13}, E_{23}$。在$\mathfrak{n}_3$中，基向量间唯一的非零括号是$[E_{12}, E_{23}] = E_{13}$，所以$\mathfrak{b}_3^{(2)} = kE_{13}$。于是$\mathfrak{b}_3^{(3)} = [kE_{13}, kE_{13}] = 0$。维数为$6, 3, 1, 0$。$kE_{13}$和$0$是阿贝尔的。$\mathfrak{b}_3$和$\mathfrak{n}_3$不是。
:::

::: solution exr:nsol-lower-central-n4
按层级规则，$\mathfrak{n}_4^i \subseteq N_{i+1}$。$\mathfrak{n}_4^0 = N_1$的基是$E_{12}, E_{13}, E_{14}, E_{23}, E_{24}, E_{34}$。由$E_{13} = [E_{12}, E_{23}]$、$E_{24} = [E_{23}, E_{34}]$和$E_{14} = [E_{12}, E_{24}]$得$\mathfrak{n}_4^1 = N_2$，基为$E_{13}, E_{14}, E_{24}$。接着$E_{14} = [E_{12}, E_{24}]$属于$[N_1, N_2]$，所以$\mathfrak{n}_4^2 = N_3 = kE_{14}$。最后$\mathfrak{n}_4^3 \subseteq N_4 = 0$。维数为$6, 3, 1, 0$。

导出列同样开始，$\mathfrak{n}_4^{(1)} = N_2$。但$\mathfrak{n}_4^{(2)} = [N_2, N_2] \subseteq N_4 = 0$。所以导出列的维数为$6, 3, 0$，且更短。
:::

::: solution exr:nsol-b2
1. $[\mathfrak{b}_2, \mathfrak{b}_2] = kE_{12}$，因为每个括号的对角部分都是$0$，且$[E_{11}, E_{12}] = E_{12}$。于是$L^{(2)} = 0$，所以导出列的维数为$3, 1, 0$，$L$是可解的。对下中央列，$L^1 = kE_{12}$，且$L^2 = [L, kE_{12}]$包含$[E_{11}, E_{12}] = E_{12}$。所以对所有$i \ge 1$，$L^i = kE_{12}$，维数为$3, 1, 1, \dots$，$L$不是幂零的。
2. $\operatorname{ad} E_{11}$把$E_{11} \mapsto 0$、$E_{12} \mapsto E_{12}$和$E_{22} \mapsto 0$映到……它的矩阵是$\operatorname{diag}(0, 1, 0)$，特征值为$1$。所以$E_{11}$不是 ad-幂零的。这与@thm:nsol-engel一致：由于$L$不是幂零的，存在某个元素不是 ad-幂零的，$E_{11}$就是其中之一。
:::

::: solution exr:nsol-ad-h
由$[h, e] = 2e$、$[h, f] = -2f$和$[e, f] = h$，在基$e, h, f$下的矩阵为

$$
\operatorname{ad} e = \begin{pmatrix} 0 & -2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{pmatrix}, \quad \operatorname{ad} h = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{pmatrix}, \quad \operatorname{ad} f = \begin{pmatrix} 0 & 0 & 0 \\ -1 & 0 & 0 \\ 0 & 2 & 0 \end{pmatrix}.
$$

映射$\operatorname{ad} e$和$\operatorname{ad} f$是严格三角的，因此是幂零的，满足$(\operatorname{ad} e)^3 = (\operatorname{ad} f)^3 = 0$。例如$f \mapsto h \mapsto -2e \mapsto 0$。映射$\operatorname{ad} h$有特征值$2 \ne 0$，所以$h$不是ad-幂零的。由@thm:nsol-engel可知，$\mathfrak{sl}_2$不是幂零的。
:::

::: solution exr:nsol-solvable-closed
1. $K^0 = K \subseteq L = L^0$，且若$K^i \subseteq L^i$，则$K^{i+1} = [K, K^i] \subseteq [L, L^i] = L^{i+1}$。对于同态$\pi$，$\pi([A, B]) = [\pi A, \pi B]$对子空间$A$和$B$成立，因此由归纳法可得$\pi(L^{i+1}) = [\pi L, \pi(L^i)] = [\pi L, (\pi L)^i] = (\pi L)^{i+1}$。若$L^n = 0$，则$K^n = 0$且$(\pi L)^n = 0$。商代数$L/I$是映射$L \to L/I$的像。
2. $J = kE_{12}$是阿贝尔的，因此是幂零的。在$\mathfrak{b}_2/J$中，每个括号都落在$J$内，因此商代数$2$维阿贝尔，且是幂零的。但由@exr:nsol-b2可知，$\mathfrak{b}_2$不是幂零的。
3. $Z(\mathfrak{b}_2) = kI$，由@exr:nsol-center可得。每个$Z(L)$的子空间都是理想，因此理想为$0$和$kI$。商代数$L/0 = \mathfrak{b}_2$不是幂零的。在$L/kI$中，类$\bar{E}_{11}$和$\bar{E}_{12}$构成一组基，且$[\bar{E}_{11}, \bar{E}_{12}] = \bar{E}_{12} \ne 0$。所以$L/kI$是满足$[x, y] = y$的代数，它不是幂零的。这与@prop:nsol-center第2部分一致：若$L/kI$是幂零的，则$L/Z(L)$是幂零的，$L$也是幂零的。
:::

::: solution exr:nsol-center
1. 设$z \in Z(\mathfrak{n}_n)$。矩阵$zE_{i,i+1}$的第$i$列中，第$i + 1$行处的元素为$z$，其余位置为$0$。矩阵$E_{i,i+1}z$的第$i + 1$行中，第$i$列处的元素为$z$，其余位置为$0$。比较元素$(r, i+1)$和$r \ne i$：$z_{ri} = 0$。元素$(i, i+1)$给出$z_{ii} = z_{i+1,i+1}$，两者都为$0$。因此$z$的第$1$至$n - 1$列都是$0$。同样，比较第$i$行可得第$2$至$n$行都是$0$。所以$z \in kE_{1n}$。反之，对$i < j$，有$E_{ij}E_{1n} = 0$和$E_{1n}E_{ij} = 0$，因为$j \ne 1$和$i \ne n$。
2. 设$z \in Z(\mathfrak{b}_n)$。对于$j \ne i$，$[E_{ii}, z]$的元素$(i, j)$是$z_{ij}$，因此$z$是对角矩阵。于是$[z, E_{i,i+1}] = (z_{ii} - z_{i+1,i+1})E_{i,i+1} = 0$，所以所有对角元素都相等，且$z \in kI$。数量矩阵位于中心。
3. $\mathfrak{b}_2$有$Z(\mathfrak{b}_2) = kI \ne 0$，且不是幂零的。
4. 由层数规则和@ex:nsol-nilpotent-examples可得$\mathfrak{n}_n^i \subseteq N_{i+1}$。反过来，对$i$用归纳法，从$\mathfrak{n}_n^0 = N_1$开始。若$\mathfrak{n}_n^i = N_{i+1}$，则层数至少为$i + 2$的单位$E_{ab}$为$[E_{a,a+1}, E_{a+1,b}]$，其中$E_{a+1,b} \in N_{i+1}$。所以$N_{i+2} \subseteq \mathfrak{n}_n^{i+1}$，对所有的$i$有$\mathfrak{n}_n^i = N_{i+1}$。最后一个非零项是$N_{n-1} = kE_{1n} = Z(\mathfrak{n}_n)$。在$L = \mathfrak{n}_3 \oplus kc$中，$c$是中心的，$L^1 = kE_{13}$且$L^2 = 0$。最后一个非零项是$kE_{13}$，但$Z(L)$是$E_{13}$和$c$的张成空间。
:::

::: solution exr:nsol-ad-of-nilpotent
1. @lem:nsol-ad-of-nilpotent的证明给出

$$
(\operatorname{ad} x)^j y = \sum_{i=0}^{j} (-1)^{j-i} \binom{j}{i} x^i y x^{j-i}.
$$

这里$x^2 = E_{13}$，$x^3 = 0$。对于$j = 4$，满足$i \le 2$和$4 - i \le 2$的项只有$i = 2$。它给出$\binom{4}{2} x^2 E_{31} x^2 = 6E_{13}E_{31}E_{13} = 6E_{13}$。所以$(\operatorname{ad} x)^4 \ne 0$，而取$n = 3$时由引理得$(\operatorname{ad} x)^5 = 0$。
2. 现在$x^{n-1} = E_{1n}$，$x^n = 0$。对于$j = 2n - 2$，满足$i \le n - 1$和$j - i \le n - 1$的项只有$i = n - 1$，符号为$(-1)^{n-1}$。它给出$(-1)^{n-1}\binom{2n-2}{n-1} E_{1n}E_{n1}E_{1n} = (-1)^{n-1}\binom{2n-2}{n-1} E_{1n}$。对于$n = 2, 3, 4, 5$，系数是$-2, 6, -20, 70$。所以在$\mathbb{Q}$上$(\operatorname{ad} x)^{2n-2} \ne 0$。
:::

::: solution exr:nsol-sl2-nilpotent-basis
1. 存在 $n(n-1)$ 矩阵 $E_{ij}$ 与 $i \ne j$ 和 $n - 1$ 矩阵 $u_i = h_i + E_{i,i+1} - E_{i+1,i}$，总共构成 $n^2 - 1 = \dim \mathfrak{sl}_n$。它们是相互独立的。在某个关系中，对角部分是独立 $h_i$ 的组合，因此 $u_i$ 的系数为 $0$，而 $E_{ij}$ 的系数为 $0$。每个 $E_{ij}$ 与 $i \ne j$ 具有平方 $0$。矩阵 $u_i$ 是行和列上 $i$ 与 $i + 1$ 的块 $\begin{pmatrix} 1 & 1 \\ -1 & -1 \end{pmatrix}$，且该块具有平方 $0$。
2. $E_{12}$、$E_{21}$和$h_1$的张成空间是$\mathfrak{sl}_2$的一个复本，该复本不可解。由@prop:nsol-solvable-closed知$\mathfrak{sl}_n$不可解，因此由@prop:nsol-nilpotent-solvable知其不是幂零元。元素$h_1$具有$[h_1, E_{12}] = 2E_{12}$，所以它不是ad-幂零元。
3. 幂零矩阵的特征多项式是$t^n$，所以它的迹是$0$。因此所有幂零矩阵都在$\mathfrak{sl}_n \ne \mathfrak{gl}_n$中，它们不张成$\mathfrak{gl}_n$。
:::

::: solution exr:nsol-irreducible-one
1. 维数为$1$的模是一个同态$\rho \colon L \to \mathfrak{gl}_1 = \mathbb{C}$，且$\mathfrak{gl}_1$是阿贝尔的。所以$\rho(E_{12}) = \rho([E_{11}, E_{12}]) = [\rho(E_{11}), \rho(E_{12})] = 0$。反过来，给定$(a, b)$，令$\rho(E_{11}) = a$、$\rho(E_{22}) = b$和$\rho(E_{12}) = 0$。括号$[E_{11}, E_{12}] = E_{12}$、$[E_{22}, E_{12}] = -E_{12}$和$[E_{11}, E_{22}] = 0$都映到$0 = 0$，所以$\rho$是同态。
2. $\mathfrak{b}_2$是可解的，因此由@cor:nsol-irreducible-one可知，每个有限维不可约模的维数都是$1$，且第1部分对它作了描述。
3. 直线$\mathbb{C}e_1$是子模，所以$\mathbb{C}^2$不是不可约的。维数为$1$的子模是公共特征向量张成的直线，由@chk:nsol-lie可知，这样的直线只有$\mathbb{C}e_1$。所以$\mathbb{C}^2$不是两条这样的直线之和。
:::

::: solution exr:nsol-dim-three-series
按@prop:nsol-dim-three的顺序，取$\mu \ne 0$：

| 代数 | 导出级数 | 下中央级数 | $\dim Z(L)$ |
| --- | --- | --- | --- |
| 阿贝尔 | 3, 0 | 3, 0 | 3 |
| 海森堡 | 3, 1, 0 | 3, 1, 0 | 1 |
| $[x, y] = y$加一条线 | 3, 1, 0 | 3, 1, 1 | 1 |
| $L_\mu$ | 3, 2, 0 | 3, 2, 2 | 0 |
| 幂零若尔当块 | 3, 2, 0 | 3, 2, 2 | 0 |
| $\mathfrak{sl}_2$ | 3, 3 | 3, 3 | 0 |

对于$L_\mu$和幂零若尔当代数，$L^2 = [L, D] = \operatorname{ad} x(D) = D$，因为$\operatorname{ad} x|_D$可逆。除$\mathfrak{sl}_2$外，其余都是可解的。只有阿贝尔代数和海森堡代数是幂零的。测试`TestDimThree`检验这些数值，其中$\mu = 3$。
:::

::: solution exr:nsol-compute-series
这些函数给出以下列表。

| $n$ | $\mathfrak{b}_n$的导出列 | $\mathfrak{n}_n$的下中心列 | $\mathfrak{n}_n$的导出列 |
| --- | --- | --- | --- |
| 3 | 6, 3, 1, 0 | 3, 1, 0 | 3, 1, 0 |
| 4 | 10, 6, 3, 0 | 6, 3, 1, 0 | 6, 3, 0 |
| 5 | 15, 10, 6, 1, 0 | 10, 6, 3, 1, 0 | 10, 6, 1, 0 |
| 6 | 21, 15, 10, 3, 0 | 15, 10, 6, 3, 1, 0 | 15, 10, 3, 0 |

$\mathfrak{b}_n$的下中心列止于$\mathfrak{n}_n$，各步维数依次为$6, 3, 3$、$10, 6, 6$、$15, 10, 10$、$21, 15, 15$。当$n = 4, 5, 6$时，$\mathfrak{n}_n$的导出长度小于其下中心长度。当$n = 3$时，两者都是$2$。
:::

::: solution exr:nsol-lean
```lean
import Mathlib

example (K L : Type*) [Field K] [LieRing L] [LieAlgebra K L] [FiniteDimensional K L]
    (h : ∀ x : L, IsNilpotent (LieAlgebra.ad K L x)) : LieRing.IsNilpotent L := by
  exact (LieAlgebra.isNilpotent_iff_forall (R := K)).mpr h
```

名字`LieAlgebra.isNilpotent_iff_forall`在Mathlib中是@thm:nsol-engel。参数`(R := K)`指定域，Lean无法从目标中推断出它。
:::

::: solution exr:nsol-engel-common
1. 对于$a \in K$，$\operatorname{ad} a$把$L$映到$L$，把$K$映到$K$，所以它作用在$L/K \ne 0$上。由@lem:nsol-ad-of-nilpotent可知，$\operatorname{ad} a$在$\mathfrak{gl}(V)$上幂零，因此在$L/K$上也幂零。$K$在$\mathfrak{gl}(L/K)$中的像是幂零映射构成的李代数，维数至多为$\dim K < \dim L$。由归纳法，它消去某个非零类$y + K$。所以$y \notin K$，且对所有$a \in K$有$[a, y] \in K$。
2. 若$L \ne 0$，取$K_1 = kx$，其中$x \ne 0$。若$K_i \ne L$，第1部分给出$y \notin K_i$，满足$[y, K_i] \subseteq K_i$。则$K_{i+1} = K_i + ky$对括号封闭，且$K_i$是它的理想。每一步维数增加$1$，所以链最终达到$L$。
3. 若$L = 0$，每个非零向量都可行。否则$W_0 = V \ne 0$。设$W_i \ne 0$，$K_{i+1} = K_i + ky$。对$w \in W_i$和$a \in K_i$，有$a(yw) = y(aw) - [y, a]w = 0$，因为$[y, a] \in K_i$。所以$y$把$W_i$映到$W_i$。它在该处幂零，因此消去$W_i$中某个$w \ne 0$。这个$w$被$K_i$和$y$消去，所以$w \in W_{i+1}$。最后$W_m \ne 0$，且$L$消去$W_m$中的每个非零向量。
:::

::: solution exr:nsol-invariance
1. @lem:nsol-invariance的证明只在最后一行用到特征。那里$m = \dim U \le n < p$且$m \ge 1$，所以在$k$中$m \ne 0$，且$m\lambda([a, x]) = 0$仍然给出$\lambda([a, x]) = 0$。
2. @thm:nsol-lie的证明用了三个事实。可解代数$L \ne 0$有余维数$1$的理想$K$，这在任意域上都成立。由第1部分，引理成立，因为每个子代数都作用在同一个$V$上。而且，空间$W \ne 0$上的每个映射都有特征向量，因为$k$是代数闭域。所以同样的归纳法可行。
3. 在$\mathbb{F}_p$的代数闭包上，@prop:nsol-char-p给出$\mathfrak{gl}(V)$的一个可解子代数，它有$\dim V = p$，且没有公共特征向量。
:::

::: solution exr:nsol-char-p
1. 这里$x e_i = e_{i+1}$的下标对$5$取模，因此$x^5 = 1$。特征值$c$属于$x$，满足$c^5 = 1$，且$c^5 - 1 = (c - 1)^5$在$\mathbb{F}_5$中，所以$c = 1$。向量$v = \sum v_i e_i$有$xv = \sum v_{i-1} e_i$。因此$xv = v$表示$v_0 = v_1 = \dots = v_4$，而$x$的特征向量是$u = e_0 + e_1 + e_2 + e_3 + e_4$的非零倍数。特征值$0, 1, 2, 3, 4$属于$y$互不相同，因此$y$的特征向量是五个向量$e_i$的非零倍数。向量$u$有五个非零坐标，因此它不是任何$e_i$的倍数，没有共同的特征向量。Go函数`CommonEigenvectorsMod`找出相同的直线。
2. 设$W \ne 0$为一个子模。它在$y$下不变，且$y$有互异的特征值，因此$W$由它所包含的$e_i$张成。所以存在某个$e_i \in W$。然后$x$给出$e_{i+1}, e_{i+2}, \dots$，所有下标对$p$取模，因此得$W = k^p$。该模是维数为$p > 1$的不可约模，尽管$L$是可解的。
3. 因为$\operatorname{ad} y$是导子，所以由归纳法得$[y, x^j] = [y, x]x^{j-1} + x[y, x^{j-1}] = x^j + (j - 1)x^j = jx^j$。交换子的迹为$0$，因此对$j \ge 1$有$j\operatorname{tr}(x^j) = 0$和$\operatorname{tr}(x^j) = 0$。所以$x$的特征值的幂和都是$0$。由牛顿恒等式，特征多项式中除首项系数外的所有系数都是$0$，所以特征多项式是$t^n$，且$x$是幂零的。在特征$p$下，论证有两处失效：$j\operatorname{tr}(x^j) = 0$对$j = p$不起作用，而且牛顿恒等式要用到除以不超过$n$的整数。事实上，$k^p$的移位算子对每个$j \ge 1$都有$\operatorname{tr}(x^j) = 0$：当$p$不整除$j$时，$x^j$会移动每个$e_i$；否则$x^j = 1$，迹为$p = 0$。但它不是幂零的。
:::

::: solution exr:nsol-no-abelian
1. 一个幂零理想是可解的，因此它位于$\operatorname{Rad} L$中。所以如果$L$是半单的，它的唯一幂零理想是$0$。反之，一个阿贝尔理想是幂零的。如果没有非零的幂零理想，则没有非零的阿贝尔理想，且由@prop:nsol-no-abelian知$L$是半单的。
2. $[b, E_{12}] \in kE_{12}$ 和 $[b, I] = 0$ 对于 $b \in \mathfrak{b}_2$ 成立，所以 $N$ 是一个理想，且是阿贝尔的，因此是幂零的。设 $J$ 为一个幂零理想。若 $E_{12} \notin J$，则 $[\mathfrak{b}_2, J] \subseteq J \cap kE_{12} = 0$，所以 $J \subseteq Z(\mathfrak{b}_2) = kI \subseteq N$。若 $E_{12} \in J$ 且 $J \ne kE_{12}$，则 $J \ne \mathfrak{b}_2$，因为 $\mathfrak{b}_2$ 不是幂零的。所以 $J$ 由 $E_{12}$ 和一些 $v = aE_{11} + bE_{22}$ 张成。于是 $[v, E_{12}] = (a - b)E_{12}$。若 $a \ne b$，则 $J$ 是对 $[x, y] = y$ 成立的代数，它不是幂零的。所以 $a = b$ 且 $J = N$。这里 $\operatorname{Rad} \mathfrak{b}_2 = \mathfrak{b}_2$ 大于 $N$。
:::

::: solution exr:nsol-weakly-closed
对于子集 $S \subseteq W$，$S^*$ 是一个没有单位元的结合代数。对于 $a \in W$，$\{a\}^*$ 是 $a$ 的幂所张成的空间，且是幂零的。在满足 $S^*$ 幂零的 $W$ 的子集 $S$ 中，选取维数最大的一个，记为 $A = S^*$。设 $A^N = 0$。若 $W \subseteq A$，则 $W^* = A$，问题得证。因此假设某个 $b_0 \in W$ 不在 $A$ 中，并令 $S_0 = W \cap A$。则 $S_0^* = A$。

第一步：对每一个$a \in S_0$，用$b \notin A$和$ba + \gamma ab \in A$求得$b \in W$，并用$\gamma = \gamma(b, a)$。若$b_0$不成立，则选择$a_1 \in S_0$，并用$b_1 = b_0 a_1 + \gamma_1 a_1 b_0 \notin A$。然后得到$b_1 \in W$，因为$W$是弱闭的。再用$b_1$重复此过程。由归纳法可知，$b_j$位于空间$A^i b_0 A^{j - i}$的和中，其中$A^0 b_0 A^j$表示$b_0 A^j$。对于$j \ge 2N - 1$，每一项具有$i \ge N$或$j - i \ge N$，因此$b_j = 0 \in A$。故该过程在某个$b = b_j \notin A$处停止，并具有该性质。

第二步。然后 $bA \subseteq Ab + A$。事实上，$A$ 由形如 $a_1 \cdots a_r$ 的乘积张成，其中 $a_i \in S_0$，且 $ba_1 = -\gamma a_1 b + c$，其中 $c \in A$。对 $r$ 归纳，得 $ba_1 \cdots a_r = -\gamma a_1 (b a_2 \cdots a_r) + c a_2 \cdots a_r \in Ab + A$。因此对所有 $i \ge 1$ 有 $bA^i \subseteq A^i b + A^i$。

第三步：设$V_i = A^i V$，其中$V_0 = V$。则$V = V_0 \supseteq V_1 \supseteq \dots \supseteq V_N = 0$，$A$ 将$V_i$映入$V_{i+1}$，且由第二步知$bV_i \subseteq A^i bV + A^i V \subseteq V_i$。在$V_{i+1}$与$V_i$之间，插入空间$V_{i+1} + b^j V_i$，其中$j = 0, 1, 2, \dots$。由于$b$是幂零的，它们从$V_i$降到$V_{i+1}$。我们得到从$V$到$0$的子空间链，且$S_0 \cup \{b\}$中的每个元素都把链中的每个空间映入下一个空间。若该链有$M$步，则任意$M$个这样的元素的乘积是$0$。因此$(S_0 \cup \{b\})^*$是幂零的。它包含$A$和$b \notin A$，所以比$A$大。这与$A$的选取矛盾。故$W \subseteq A$，且$W^*$是幂零的。

对于@thm:nsol-engel-common，令$W = L \subseteq \mathfrak{gl}(V)$，一组幂零映射满足$ab - ba \in L$，因此$\gamma = -1$成立。令$A = W^*$，并令$i$为最大的满足$A^i V \ne 0$的值。则$A$消去$A^i V$。对于@thm:nsol-engel，取$W = \operatorname{ad} L$。则$(W^*)^N = 0$给出$\operatorname{ad} x_1 \cdots \operatorname{ad} x_N = 0$对所有$x_i \in L$成立，所以$L^N = 0$。
:::

::: solution exr:nsol-vector-fields
1. 设$D_p$为$u \mapsto pu'$作用在$\mathbb{C}[x]$上的映射。则$D_p D_q u - D_q D_p u = p(qu')' - q(pu')' = (pq' - p'q)u'$，因此$[D_p, D_q] = D_{pq' - p'q}$。映射$p\,\partial \mapsto D_p$是线性的且是单射，因为$D_p(x) = p$。所以括号与映射的交换子一致，雅可比恒等式成立。多项式$x^j\,\partial$线性无关，因此维数是无限的。
2. $[e, h] = [\partial, -2x\,\partial] = -2\,\partial = -2e$、$[e, f] = [\partial, -x^2\,\partial] = -2x\,\partial = h$和$[h, f] = [-2x\,\partial, -x^2\,\partial] = 2(2x^2 - x^2)\,\partial = 2x^2\,\partial = -2f$。这些是$\mathfrak{sl}_2$的括号，而$e, h, f$是独立的。
3. 设$L$是维数为$n$的子代数，设$D$是多项式$p$的次数集合，其中$p\,\partial \in L$和$p \ne 0$。通过首项的行化简可得一组次数互异的基，因此$D$有$n$个元素。若$p = x^a + \dots$且$q = x^b + \dots$，则$pq' - p'q = (b - a)x^{a+b-1} + \dots$。所以若$a, b \in D$且$a \ne b$，则$a + b - 1 \in D$。设$m$是$D$中的最大元素。若某个$a \in D$的次数为$2 \le a < m$，则$a + m - 1 > m$位于$D$中，这不可能。因此$D \subseteq \{0, 1, m\}$，且$n \le 3$。
:::

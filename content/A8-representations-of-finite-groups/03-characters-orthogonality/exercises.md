---
title: 练习
---

::: exercise exr:chor-regular-character {level=1}
设$\chi_{\mathrm{reg}}$是$G$的正则表示的特征。

1. 利用@alg:rgal-regular中的矩阵来证明$\chi_{\mathrm{reg}}(1) = |G|$和$\chi_{\mathrm{reg}}(g) = 0$对于$g \ne 1$成立。
2. 对$S_3$，计算三个不可约特征的$\langle \chi_{\mathrm{reg}}, \chi \rangle$，并在每个共轭类上检验结果。
3. 证明 $\langle \chi_{\mathrm{reg}}, \chi_{\mathrm{reg}} \rangle = |G|$。
:::

::: exercise exr:chor-s3-permutation {level=1}
设$\pi$为$S_3$在$\{1, 2, 3\}$上的特征。证明$\langle \pi, \pi \rangle = 2$与$\langle \pi, 1 \rangle = 1$，并推得$\pi - 1$是平面的特征。
:::

::: exercise exr:chor-s4-exterior {level=1}
设$V$为$S_4$的标准表示。

1. 利用@fig:chor-eigenvalues的特征值，在每一类中计算$\sum_{i<j}\lambda_i\lambda_j$。
2. 用@prop:chor-sym-alt检验结果。
3. 证明$\Lambda^2 V$不可约，且其特征标为$\chi_3'$。
:::

::: exercise exr:chor-c4-table {level=1}
设$C_4 = \langle g \rangle$，并对$k = 0, 1, 2, 3$令$\chi_k(g^j) = i^{kj}$。

1. 证明$\chi_k$是正交归一的。
2. 平面旋转直角给出$C_4$的一个表示。求其特征，并把它写成$\chi_k$的和。
:::

::: exercise exr:chor-basic-proof {level=2}
本题用内积证明@prop:chor-basic的第2和第3部分。

1. 设$(u, v)$是$V$上的厄米内积。证明$\langle u, v \rangle_G = \sum_g (\rho(g)u, \rho(g)v)$是满足$\langle \rho(h)u, \rho(h)v \rangle_G = \langle u, v \rangle_G$的厄米内积。
2. 由此推出，在对$\langle \cdot, \cdot \rangle_G$标准正交的基下，每个$\rho(g)$都是酉矩阵。
3. 由此推出$\rho(g)$可对角化，其特征值的绝对值为$1$，且$\chi(g^{-1}) = \overline{\chi(g)}$。
:::

::: exercise exr:chor-sym-alt-proof {level=2}
不借助特征向量证明@prop:chor-sym-alt。设$T$是$\mathbb{C}^n \otimes \mathbb{C}^n$上的交换算子，$A$是$n \times n$矩阵。

1. 证明 $\operatorname{tr}((A \otimes A)T) = \operatorname{tr}(A^2)$。
2. 证明$\frac{1}{2}(1 + T)$是沿$\mathrm{Alt}$到$\mathrm{Sym}$上的投影，且与$A \otimes A$可交换。
3. 推导$A \otimes A$在$\mathrm{Sym}$上的迹，以及在$\mathrm{Alt}$上的迹，从而得到该命题。
:::

::: exercise exr:chor-kernel {level=2}
设$\rho$的特征为$\chi$。

1. 证明$\chi(g) = \chi(1)$当且仅当$\rho(g) = I$。
2. 由此推出$\ker\rho = \{g : \chi(g) = \chi(1)\}$，因此特征可以确定核。
3. 求 $S_4$ 的五个不可约特征的核。
:::

::: exercise exr:chor-sum-squares-proof {level=2}
1. 由@thm:chor-basis证明@cor:chor-sum-squares：计数$\mathcal{C}(G)$的一个基，将$\chi_{\mathrm{reg}}$在基$\operatorname{Irr}(G)$中展开。
2. 兰兰和本的群$D_4$和$Q_8$的阶分别为$8$和$5$类。求它们不可约特征的度数。
:::

::: exercise exr:chor-dihedral-count {level=2}
设$D_n = \langle r, s \rangle$的阶为$2n$，满足$r^n = s^2 = 1$和$srs^{-1} = r^{-1}$，对$n \ge 3$成立。

1. 求$D_n$的类，并证明当$n$为奇数时有$(n + 3)/2$类，当$n$为偶数时有$(n + 6)/2$类。
2. 设$\rho_k$把$r$映为转角$2\pi k/n$的旋转，把$s$映为反射。证明满足$0 < k < n/2$的$\rho_k$不可约且两两不等价。
3. 使用@cor:chor-sum-squares求$D_n$的线性特征标个数以及所有不可约特征标的度数。
:::

::: exercise exr:chor-s3-class-sums {level=2}
在$\mathbb{C}[S_3]$中，令$z_1 = 1$，令$z_2$为三个反射之和，且$z_3 = r + r^2$。

1. 证明 $z_2^2 = 3z_1 + 3z_3$、$z_2z_3 = 2z_2$ 和 $z_3^2 = 2z_1 + z_3$。
2. 验证第3.6节中的三位主角是否满足这些乘积关系。
3. 用$z_1, z_2, z_3$表示三个中心幂等元，并检验第1部分中平面的$e_\chi^2 = e_\chi$。
:::

::: exercise exr:chor-cube-compute {level=2 compute=true}
构建立方体的$24$次旋转，如同@exr:rgal-cube-diagonals所示，作为$\{-1, 0, 1\}^3$中$26$个非零向量的置换。具有一个非零分量的$6$个向量是面中心，具有两个非零分量的$12$个向量是棱中点，具有三个非零分量的$8$个向量是顶点。通过在对角线上作用，将每个旋转与其在$S_4$中的类匹配。然后计算在面上、棱上和顶点上的置换特征，并用@alg:chor-decompose进行分解。
:::

::: exercise exr:chor-lean-char-one {level=2 lean=true}
Mathlib 将有限维表示 $\rho$ 的特征定义为 `ρ.character`，即函数 $g \mapsto \operatorname{tr}\rho(g)$。证明 @prop:chor-basic、$\chi(1) = \dim V$ 的第一个断言，可用 `Representation.char_one`，也可直接展开定义来证明。

```lean
import Mathlib

example {k G V : Type*} [Field k] [Group G] [AddCommGroup V] [Module k V]
    [FiniteDimensional k V] (ρ : Representation k G V) :
    ρ.character 1 = Module.finrank k V := by
  sorry
```
:::

::: lean exr:chor-lean-char-one
:::

::: exercise exr:chor-orthogonality-proof {level=3}
用不变量证明@thm:chor-orthogonality。

1. 对表示 $U$，证明 $p = \frac{1}{|G|}\sum_g \rho_U(g)$是到 $U^G$ 上的投影，因此 $\dim U^G = \frac{1}{|G|}\sum_g \chi_U(g)$。
2. 由此推出 $\dim \operatorname{Hom}_G(V, W) = \langle \chi_W, \chi_V \rangle$。
3. 用舒尔引理，求不可约表示 $V$ 与 $W$ 的 $\dim \operatorname{Hom}_G(V, W)$，并得出结论。
:::

::: exercise exr:chor-idempotents-proof {level=3}
在 $\mathbb{C}[G]$ 中计算，证明@thm:chor-central-idempotents的第1部分和第3部分。

1. 利用证明@thm:chor-orthogonality时给出的矩阵元素间的关系，对 $\chi, \psi \in \operatorname{Irr}(G)$ 和 $g \in G$，证明：
$$ \frac{1}{|G|}\sum_{h \in G}\chi(h)\psi(h^{-1}g) = \begin{cases} \chi(g)/\chi(1) & \text{if } \psi = \chi, \\ 0 & \text{otherwise.} \end{cases} $$
2. 由此推出：对 $\psi \ne \chi$ 和 $e_\chi^2 = e_\chi$，有 $e_\chi e_\psi = 0$。
3. 使用@cor:chor-regular证明$\sum_\chi e_\chi = 1$。
4. 证明$e_\chi$是中心元。
:::

::: exercise exr:chor-fourier-proof {level=3}
1. 设$f$是类函数，$\rho$是特征为$\chi$的不可约表示。证明$\hat{f}(\rho)$是标量 $\frac{|G|}{\chi(1)}\langle f, \overline{\chi} \rangle$。
2. 推导出对于类函数，公式@thm:chor-fourier-inversion的逆公式为$f = \sum_{\chi}\langle f, \chi \rangle\chi$。
3. 对 $S_3$ 上的函数检验普朗歇尔公式：该函数在反射上取 $1$，在其余元素上取 $0$。
:::

::: exercise exr:chor-virtual-proof {level=3}
1. 证明一个类函数$\theta$属于$R(G)$当且仅当$\langle \theta, \chi \rangle \in \mathbb{Z}$对所有$\chi \in \operatorname{Irr}(G)$成立。
2. 设 $\theta \in R(G)$，且 $\langle \theta, \theta \rangle = 2$。证明：对两个不同的不可约特征，有 $\theta = \pm\chi \pm \psi$。
3. 对于$S_4$，利用@prop:chor-virtual-irreducible以及$\chi_2$和$\chi_3$的值，证明$\theta = \chi_3^2 - 1 - \chi_2 - \chi_3$是一个不可约特征。
:::

::: exercise exr:chor-group-determinant {level=4 source=frobenius1896b}
为每个$g \in G$取一个变量$x_g$。群决定式是$\Theta(G) = \det(x_{gh^{-1}})_{g, h \in G}$。

1. 证明矩阵$(x_{gh^{-1}})$是$\sum_g x_g\rho_{\mathrm{reg}}(g)$。
2. 使用@cor:chor-regular证明$\Theta(G) = \prod_\rho \det\bigl(\sum_g x_g\rho(g)\bigr)^{d_\rho}$，每类不可约表示取一个$\rho$。
3. 推导戴德金的结果：对于阿贝尔群$G$，$\Theta(G)$是线性形式$\sum_g \lambda(g)x_g$在线性特征$\lambda$上的乘积。
4. 对$S_3$，求$\Theta(S_3)$的因式及其次数。证明：当 $x_g = 0$ 对每次反射 $g$ 都成立时，次数为 $2$ 的因式变为 $(x_1 + \omega x_r + \omega^2 x_{r^2})(x_1 + \omega^2 x_r + \omega x_{r^2})$。
:::

::: exercise exr:chor-basis-fourier {level=4 source=serre1977}
在不使用 A6 的情况下证明@thm:chor-basis。

1. 设$\varphi \in \mathcal{C}(G)$，$\rho$是次数为$n$、特征为$\chi$的不可约表示。证明$\rho_\varphi = \sum_g \overline{\varphi(g)}\rho(g)$是标量 $\frac{|G|}{n}\langle \chi, \varphi \rangle$。
2. 假设$\varphi$与每一个不可约特征正交。证明$\sum_g \overline{\varphi(g)}\sigma(g) = 0$对每一个表示$\sigma$成立。
3. 将第2部分应用于正则表示和向量$1 \in \mathbb{C}[G]$，可得$\operatorname{Irr}(G)$张成$\mathcal{C}(G)$。
:::

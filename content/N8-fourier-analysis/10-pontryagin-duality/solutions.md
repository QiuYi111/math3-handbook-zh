---
title: 答案与解法
---

## 自我检测

::: answer chk:pont-examples
1. 该方程对所有$n \in \mathbb{Z}$给出$\chi(0) = 1$和$\chi(n) = \chi(1)^n$。
2. 数值为$3$和$\frac13$。
3. 不对，它在$0$处为$x = \frac{1}{4\xi}$，且解的模为$1$。
:::

::: answer chk:pont-lca
1. $\mathbb{T}^2$是紧集，$\mathbb{Z}$是离散的，$\mathbb{R} \times \mathbb{Z}/2\mathbb{Z}$既不是紧集也不是离散的。
2. 它在$N$处为$0$，在$0$其他地方。
3. $(f * f)(x)$是$[0, 1] \cap [x - 1, x]$的长度。它在$x$上取$[0, 1]$，在$2 - x$上取$[1, 2]$，其余各点取$0$。
:::

::: answer chk:pont-dual
1. 对于$\xi \in \mathbb{Z}$，由于$\chi_\xi(1) = e^{2\pi i \xi}$。
2. 取$K = \{1\}$。由于$|e^{i\theta} - 1| = 2 \big| \sin \frac{\theta}{2} \big|$，该数为$\varepsilon = 2 \sin \frac{\pi}{12}$。
3. 当$\chi = 1$时$\varphi_\chi$成立，所以可以应用@eq:pont-multiplicative。
:::

::: answer chk:pont-fourier
1. $\hat f(1) = \int_G f(x) \, dx$.
2. 是的，根据@thm:pont-compact-discrete的第2部分。
3. 在对角线上，$e^{i(n_1 \theta_1 + n_2 \theta_2)}$等于$e^{i(n_1 + n_2)\theta}$。当$n_2 = -n_1$时，它是常数。
:::

::: answer chk:pont-positive-definite
1. 由@eq:pont-positive-bound得$|\varphi(x)| \le \varphi(0) = 0$。
2. 不是。它在$0$处的值是$0$，但它不是零函数。
3. 在$\xi = 0$处的单位质量$\delta_0$。
:::

::: answer chk:pont-plancherel
1. $\mathbb{T}$上的系数是$2\pi$，所以$\mathbb{Z}$中每个点的质量都是$\frac{1}{2\pi}$。
2. 它就是$\sum_n 4^{-|n|} = \frac{1}{2\pi} \int_{-\pi}^{\pi} \frac{9}{(5 - 4\cos\theta)^2} \, d\theta$。左边等于$1 + 2 \cdot \frac13 = \frac53$。
3. 我们需要$\frac{1}{100 h} = h$，所以$h = \frac{1}{10}$。
:::

::: answer chk:pont-duality
1. 在$\mathbb{Z}$上，$e_\theta(n) = e^{in\theta}$，且$e_\theta e_\eta = e_{\theta + \eta}$。
2. $H^\perp$是角$\frac{2\pi k}{5}$的集合，其中$0 \le k < 5$。映射$\theta \mapsto 5\theta$给出$\mathbb{T}/H^\perp \cong \mathbb{T}$，它是$5\mathbb{Z} \cong \mathbb{Z}$的对偶。
3. 是的。由@thm:pont-duality，它是$G = \hat{\mathbb{Q}}$；由@thm:pont-compact-discrete，它是紧的。
:::

::: answer chk:pont-link-p3
1. $\frac12(\delta_1 + \delta_{-1})$。这个变量取$1$或$-1$，各以概率$\frac12$。
2. 这些点的矩阵以$(1, \frac34, 0)$、$(\frac34, 1, \frac34)$、$(0, \frac34, 1)$为行。它的行列式是$\frac{7}{16} - \frac{9}{16} = -\frac18 < 0$。
3. 当$s < |t|$时，被积函数是$0$。所以积分是$\int_{|t|}^\infty (s - |t|) e^{-s} \, ds = e^{-|t|} \int_0^\infty u e^{-u} \, du = e^{-|t|}$。
:::

## 解法

::: solution exr:pont-z6
特征（角色）是$\chi_k(j) = e^{2\pi i jk/6}$，其中$k = 0, \dots, 5$时的值为$\chi_k(1) = e^{\pi i k/3}$。对偶群由$\chi_1$和$\chi_5$生成。由于$\chi_k(3) = (-1)^k$，在$\{0, 3\}$上取值为$1$的特征是$\chi_0, \chi_2, \chi_4$。
:::

::: solution exr:pont-torus
由于$A$的元素都是整数，$\theta \mapsto A\theta$在$\mathbb{R}^m / 2\pi\mathbb{Z}^m$上定义良好。我们有$n \cdot A\theta = (A^{\mathsf T} n) \cdot \theta$，所以$\chi_n(A\theta) = e^{i (A^{\mathsf T} n) \cdot \theta} = \chi_{A^{\mathsf T} n}(\theta)$。
:::

::: solution exr:pont-circle-haar
当$n = 0$时，积分是$1$。当$n \ne 0$时，由@eq:pont-orthogonal可知它是$0$。$\mu$在$z \mapsto z^2$下的像$\mu'$的质量是$1$。它在乘以$w^2$下不变，因为$\mu$在乘以$w$下不变。圆上每个点都是平方，所以$\mu'$是质量为$1$的哈尔测度，且$\mu' = \mu$。
:::

::: solution exr:pont-dual-z
设$H$是$\mathbb{T}$的闭子群。零化子$H^\perp$是$\mathbb{Z}$的子群，所以它具有形式$m\mathbb{Z}$，其中$m \ge 0$。由@prop:pont-subgroups的第2部分，$H = (H^\perp)^\perp$是所有满足$m\theta \in 2\pi\mathbb{Z}$的$\theta$组成的集合。当$m = 0$时，这是$\mathbb{T}$。当$m \ge 1$时，它是$m$个角$\frac{2\pi k}{m}$组成的群。

第2部分利用$\mathbb{T}/H$的对偶性。不用对偶性，结论也很清楚。如果$H$有任意小的正角，则$H$稠密，且等于$\mathbb{T}$。否则$H$由其最小正角$a \le 2\pi$生成，且$2\pi$是$a$的倍数。
:::

::: solution exr:pont-dual-r
对数是从$G$到$\mathbb{R}$的拓扑群同构。在$t = \log x$下，它把$\frac{dx}{x}$映为$dt$。所以特征是$x \mapsto x^{i\lambda} = e^{i\lambda t}$，其中$\lambda \in \mathbb{R}$。由于$\lambda = 2\pi \xi$，对偶测度是$\frac{d\lambda}{2\pi}$。变换为
$$ \hat f(\lambda) = \int_0^\infty x e^{-x} x^{-i\lambda} \, \frac{dx}{x} = \int_0^\infty x^{-i\lambda} e^{-x} \, dx = \Gamma(1 - i\lambda) . $$
:::

::: solution exr:pont-total-mass
1. 我们有$\hat 1(\chi) = \int_G \overline{\chi} \, d\mu$。由@eq:pont-orthogonal，当$\chi = 1$时这是$M$，对其他每个$\chi$则是$0$。群$\hat G$是离散的，每个点有相同的对偶质量$c$。对函数$1$做反演，得到$1 = cM$。
2. 设 $f(0) = 1$ 和 $f(x) = 0$ 对应于 $x \ne 0$。则 $\hat f(\chi) = m$ 对每个 $\chi$ 成立，且在紧群 $\hat G$ 上可积。在 $0$ 处取反演得 $1 = m \, \nu(\hat G)$，其中 $\nu$ 是对偶测度。
:::

::: solution exr:pont-exp-positive
对于$x \ge 0$我们得到$(f * f^*)(x) = \int f(x + y) f(y) \, dy = \int_0^\infty e^{-x - 2y} \, dy = \frac12 e^{-x}$。对于$x < 0$，积分区域是$y > -x$，且它是$\frac12 e^{x}$。所以$e^{-|x|} = 2 (f * f^*)(x)$。@eq:pont-square中的计算适用于这个$f$，因为所有积分都绝对收敛。
:::

::: solution exr:pont-schur
固定点 $x_j$，设 $a_{jk} = \varphi(x_j - x_k)$ 和 $b_{jk} = \psi(x_j - x_k)$。矩阵 $(b_{jk})$ 是埃尔米特且半正定的。由谱定理 $b_{jk} = \sum_l v_{lj} \overline{v_{lk}}$，存在复数 $v_{lj}$。因此
$$ \sum_{j, k} a_{jk} b_{jk} \, z_j \overline{z_k} = \sum_l \sum_{j, k} a_{jk} \, (z_j v_{lj}) \, \overline{(z_k v_{lk})} \ge 0 . $$
所以$\varphi\psi$是正定的，每一个幂$\varphi^n$也是正定的。$e^\varphi = \sum_n \frac{\varphi^n}{n!}$的部分和是正定的，其极限也是正定的。
:::

::: solution exr:pont-which
- $\cos^2 2\pi x = \frac12 + \frac12 \cos 4\pi x$是正定的，对应的测度是$\frac12 \delta_0 + \frac14 (\delta_2 + \delta_{-2})$。
- $\frac{1}{1 + x^2}$是正定的，其密度为$\pi e^{-2\pi|\xi|}$。事实上$2\pi \int_0^\infty e^{-2\pi\xi} \cos 2\pi x\xi \, d\xi = \frac{1}{1 + x^2}$。
- $e^{-x^4}$不是正定的。假设$\nu$表示它。那么$\int \frac{4 \sin^2 \pi x\xi}{x^2} \, d\nu(\xi) = \frac{2 - 2e^{-x^4}}{x^2}$，当$x \to 0$时它趋于$0$。由法图引理，$\int 4\pi^2 \xi^2 \, d\nu(\xi) = 0$，所以$\nu$是$\delta_0$的倍数，该函数就会是常数。
- $\varphi(x) = \cos 2\pi x - \frac12$并不成立。我们有$\varphi(0) = \frac12$和$\varphi(\frac12) = -\frac32$，与@eq:pont-positive-bound相矛盾。
:::

::: hint exr:pont-dual-examples
在第1部分，某个$a > 0$满足$\int_0^a \chi \ne 0$，否则$\chi = 0$几乎处处成立。然后用@thm:pont-dual-examples证明中的第一个公式。在第2部分，取$\mathbb{R}$在$\mathbb{Q}$上的一组基，其中包含$1$。它给出一个$\mathbb{Q}$-线性的$g \colon \mathbb{R} \to \mathbb{Q}$，满足$g(1) = 0$和$g \ne 0$，所以$g$是满射。于是$\chi = e^{2\pi i g}$在$\mathbb{Q}$上等于$1$。如果它连续，就处处等于$1$，但对某个$x$有$g(x) = \frac12$。
:::

::: hint exr:pont-compact-discrete
在第一部分中，空间$L^2(G)$是可分的，且由@eq:pont-orthogonal可知，这些特征构成该空间中的正交归一系。在第二部分中，设$x_1, x_2, \dots$为$G$的点。证明$d(\chi, \psi) = \sum_k 2^{-k} |\chi(x_k) - \psi(x_k)|$是每一点处收敛拓扑的度量。
:::

::: hint exr:pont-plancherel
特征的有限线性组合构成一个代数，它包含常数，并且对共轭封闭。由斯通–魏尔斯特拉斯定理，它在$C(G)$中稠密，所以特征是$L^2(G)$的正交归一基。由此得到@eq:pont-plancherel，并且该映射是满射，因为每个平方可和的系数族都会出现。若$\sum |\hat f(\chi)| < \infty$，则级数$\sum \hat f(\chi) \chi$一致收敛到一个函数，其变换为$\hat f$。属于$L^1(G)$且变换为$0$的函数就是$0$，因为它与每个连续函数的积分都为零。
:::

::: hint exr:pont-duality
设 $K = \hat{\hat G}$。它是一个紧集，且 $x \mapsto e_x$是将 $G$同胚到 $K$的一个闭子群 $A$的映射。对于 $\gamma \in \hat G$，定义 $E_\gamma(\omega) = \omega(\gamma)$在 $K$上的作用。函数 $E_\gamma$能区分 $K$中的点，因此它们的线性组合在 $C(K)$中是稠密的。对于 $\gamma \ne 1$，函数 $E_\gamma$关于 $K$的哈恩测度的积分等于 $0$，也等于关于 $A$的哈恩测度的积分。所以质量为 $1$的两个测度一致。若 $A \ne K$，则存在一个连续函数 $g \ge 0$在 $A$上满足 $g = 0$，且在 $g \ne 0$处取值，这将导致矛盾。
:::

::: hint exr:pont-krein
在点$x, y, 0$处，形式$\langle z, w \rangle = \sum_{j,k} \varphi(x_j - x_k) z_j \overline{w_k}$关于$\mathbb{C}^3$是半正定的。将柯西-施瓦茨不等式应用于$z = (1, -1, 0)$和$w = (0, 0, 1)$。结论右边仅依赖于$x - y$。
:::

::: hint exr:pont-pontryagin
1. 将$H$延拓到$H + \mathbb{Z}x$。若$n \ge 1$是具有$nx \in H$的最小数，则$x$处的值是$n$次根号$\chi(nx)$；若不存在，则任取一个值均可。然后使用齐尔森引理。函数$e_x$分离紧群$\hat G$的点，因此它们的线性组合在$C(\hat G)$中是稠密的。由@eq:pont-orthogonal可知，$\hat G$的另一个特征将与所有这些函数正交。
2. 核$f(x - y)$在$G \times G$上连续。特征值$\ne 0$的特征空间是有限维的。平移通过这些空间上可交换的酉算子起作用，而公共特征向量是某个特征的倍数。若所有特征在$x$处都等于$1$，则对所有这样的$f$和所有$g$都有$\tau_x(f * g) = f * g$。令$g$逼近单位质量，并选取在$0$附近有很小支撑的$f$。
:::

::: hint exr:pont-weil
1. 对$F \in C_c(G/H)$，取$C_c(G)$中的$g \ge 0$，使$F$的支撑集上$g^\flat > 0$，并把$g \cdot (F \circ \pi)$除以$g^\flat \circ \pi$。泛函$f^\flat \mapsto \int_G f$定义良好，因为$\int_G u \cdot (f^\flat \circ \pi) = \int_G f \cdot (u^\flat \circ \pi)$。选取$u$，使其在$f$的支撑集的像上满足$u^\flat = 1$。
2. $f^\flat$在$\widehat{G/H} \cong H^\perp$上的变换是$\hat f$的限制。$f^\flat$在$0$处的反演公式是$\int_H f = \int_{H^\perp} \hat f$。取$f \in C_c(G)$，使$\hat f$在$H^\perp$上可积。
:::

::: solution exr:pont-scaling-compute
该软件包的测试计算出的最大误差为：

| $N$ | $16$ | $64$ | $256$ | $1024$ |
| --- | --- | --- | --- | --- |
| 高斯 | $2.7 \cdot 10^{-6}$ | 以下 $10^{-14}$ | 以下 $10^{-14}$ | 以下 $10^{-14}$ |
| $e^{-\lvert x \rvert}$ | $0.26167$ | $0.03408$ | $0.00123$ | $0.00029$ |

有两个错误。求和遗漏了$|x| \ge \frac{\sqrt N}{2}$处的点。由泊松求和，对所有$jh$的求和等于$\sum_m \hat f(\xi + m\sqrt N)$，但只需要$m = 0$。对于高斯函数，这两个误差的量级都是$e^{-\pi N/4}$。当$N = 16$时，这是$3.5 \cdot 10^{-6}$；当$N = 64$时，它小于$10^{-21}$。

对于$e^{-|x|}$，遗漏的点造成的误差最多约为$2 e^{-\sqrt N / 2}$，当$N = 1024$时很小。另一项误差在$\xi = -\frac{\sqrt N}{2}$处最大。代入$\hat f(\xi) \approx \frac{1}{2\pi^2 \xi^2}$后，其值约为
$$ \frac{1}{2\pi^2 N} \sum_{m \ne 0} \frac{1}{(m - \frac12)^2} = \frac{\pi^2 - 4}{2\pi^2 N} \approx \frac{0.297}{N} , $$
因为 $\sum_{m \in \mathbb{Z}} (m - \frac12)^{-2} = \pi^2$。
:::

::: solution exr:pont-lean
在 Mathlib 中，`AddChar G ℂ`是有限阿贝尔群$G$的特征群，而`AddChar.doubleDualEmb`是映射$x \mapsto e_x$。

```lean
import Mathlib.Analysis.Fourier.FiniteAbelian.PontryaginDuality

example (G : Type*) [AddCommGroup G] [Finite G] :
    Function.Bijective
      fun x : G => (AddChar.doubleDualEmb x : AddChar (AddChar G ℂ) ℂ) :=
  AddChar.doubleDualEmb_bijective

example (G : Type*) [AddCommGroup G] (x : G) (χ : AddChar G ℂ) :
    (AddChar.doubleDualEmb x : AddChar (AddChar G ℂ) ℂ) χ = χ x :=
  AddChar.doubleDualEmb_apply x χ
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::

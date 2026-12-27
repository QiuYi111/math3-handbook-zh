---
title: 答案与解法
---

## 自我检测

::: answer chk:wint-opening
1. 对于$n = 1$，迹的绝对值为$1$，因此所有均值都是$1$。
2. $\mathbb{C}^n$在$U(n)$下不可约。因此一个$m_V$是$1$，其余的是$0$，且$M_1(n) = 1$。
3. 设$c \in U(1)$。Haar测度在$g \mapsto cg$下不变。因此，$(\operatorname{tr} g)^k$的均值$m$对所有$c$满足$m = c^km$。对于$k = 1$和$k = 2$，这给出$m = 0$。
:::

::: answer chk:wint-integration
1. $J = |e^{i\theta_1} - e^{i\theta_2}|^2\,|e^{i\theta_1} - e^{i\theta_3}|^2\,|e^{i\theta_2} - e^{i\theta_3}|^2$角度和的条件仅影响环面。
2. 我们有 $|\operatorname{tr} g|^2 = 2 + 2\cos\psi$。写出 $c = \cos\psi$。均值是 $4(1 + c)^2(1 - c) = 4(1 + c - c^2 - c^3)$在圆上的平均值，即为 $4(1 - \frac12) = 2$。
3. 于是$G/T$是一个点，$|W| = 1$，并且乘积是空集。该公式表明$\int_G f = \int_T f$。
:::

::: answer chk:wint-weights
1. 乘积$e_ie_j$（其中$i \le j$）的权重为$\theta_i + \theta_j$。六个权重各不相同。最大的是$2\theta_1$。
2. 对于$U(2)$我们有$\rho = \frac12(\theta_1 - \theta_2)$，它不在$X^*(T)$中。对于$U(3)$我们有$\rho = \theta_1 - \theta_3 \in X^*(T)$。
3. 中心由$cI$与$c^3 = 1$构成。其中$e^{\omega_1} = c$且$e^{\omega_2} = c^2 = c^{-1}$。因此条件为$c^{a - b} = 1$，这意味着$a - b$能被$3$整除。这些是$\mathbb{Z}\Phi$中的权重。
:::

::: answer chk:wint-character
1. 我们有 $e^{\alpha/2}(d(t)) = e^{it}$。所以 $\chi_V = \dfrac{e^{i(m+1)t} - e^{-i(m+1)t}}{e^{it} - e^{-it}} = e^{imt} + e^{i(m-2)t} + \dots + e^{-imt}$。
2. $V$是不可约表示的和，且每个具有最高权重$\lambda$的部分贡献$A_{\lambda + \rho}$。因此，$c_\nu$是具有最高权重$\nu - \rho$的表示的重数。
3. 不对。与$A_\rho$的乘积是$A_{\theta_1 + \rho} - A_\rho$，重数不能是$-1$。该函数是两个特征的差。
:::

::: answer chk:wint-highest-weight
1. 若$d_V = 1$，则唯一的权重$\lambda$在$W$下不变。因此所有$\lambda_j$均相等，且$V(\lambda)$是行列式的幂。反之，这些幂具有维度$1$。
2. 权重是$\theta_i + \theta_j$与$i < j$的乘积，每项出现一次。在$SU(4)$上我们有$\theta_1 + \theta_2 + \theta_3 + \theta_4 = 0$，因此$-(\theta_i + \theta_j) = \theta_k + \theta_l$与另外两个下标结合。对偶表示具有相同的权重，所以这两个表示是同构的。
3. $\rho = \alpha_1 + \alpha_2$是最大的根，因此这是$V(1, 1) = \mathfrak{g}_{\mathbb{C}}$带有$\operatorname{Ad}$。零权重空间是$\mathfrak{t}_{\mathbb{C}}$，其维数为$2$。
:::

::: answer chk:wint-dimension
1. 对于$\lambda = \rho$每个因数都是$(2\rho, \alpha)/(\rho, \alpha) = 2$。
2. 两者都是$8$。该公式仅包含$\lambda_j$的差值和$V(5, 4, 3) = V(2, 1, 0) \otimes \det^3$。
3. 取 $(\alpha, \alpha) = 1$。然后取 $(\rho, \alpha) = \frac12$ 和 $(\lambda + \rho, \alpha) = \frac{m + 1}2$。由 $t = \frac s4$ 得到 $\frac{\sin(m+1)t}{\sin t}$。对于维度为 $1$ 的环面，该曲线就是整个环面，因此这就是整个特征。
:::

::: answer chk:wint-unitary
1. 第二行$(p, q)$满足$1 \ge p \ge 0 \ge q \ge -1$。由此得到$V(1, 0)$、$V(1, -1)$、$V(0, 0)$和$V(0, -1)$，它们的维数分别为$2, 3, 1, 2$。由于$V(1, 0, -1) = V(2, 1, 0) \otimes \det^{-1}$，所有模式中的元素都减小$1$。
2. 第二行是$(1, 1, 0)$或$(1, 0, 0)$。每一个都有$3$种模式，因此共有$6$种。其表示为$\Lambda^2\mathbb{C}^4$，最高权重为$\theta_1 + \theta_2$，维度为$6$。
3. 满足$|\lambda| = 3$和$\lambda_2 \ge 0$的主导权重是$(3, 0)$（其中$f = 1$）和$(2, 1)$（其中$f = 2$）。因此$M_3(2) = 1 + 4 = 5$。
:::

::: answer chk:wint-laplacian
1. $\lambda = l\alpha$ 和 $\rho = \frac\alpha2$ 给出 $c_\lambda = (l + \frac12)^2 - \frac14 = l(l + 1)$，其重数为 $(2l + 1)^2$。
2. $\Gamma(0) \cong V(0)$具有维度$1$。它包含常数，因此由常数构成。
3. 向量$X_k/\sqrt s$是新标量积下的正交归一基。因此$\Omega$以及所有$c_\lambda$都除以$s$。
:::

::: answer chk:wint-computing
1. 表格$n$在$m\frac\alpha2$处的值为$1$，在$-(m + 2)\frac\alpha2$处的值为$-1$。沿行的和为$1$，位于$m\frac\alpha2, (m - 2)\frac\alpha2, \dots, -m\frac\alpha2$，然后是$0$。
2. $V(1, 0)$的权重在程序坐标中为$(1, 0)$、$(-1, 1)$和$(0, -1)$。当$\mu + \rho = (2, 1)$时，得到$x = (3, 1)$、$(1, 2)$和$(2, 0)$。最后一个不给出任何东西。部分为$V(2, 0)$和$V(0, 1)$。
3. 循环遍历第一个因子的权重，因此使用小表格更快速。结果与因子的顺序无关。
:::

## 练习题

::: solution exr:wint-so3-means
由@ex:wint-so3，类函数的均值为$\frac1\pi\int_0^\pi f(R(\theta))(1 - \cos\theta) \, d\theta$，且$\operatorname{tr} R(\theta) = 1 + 2c$，其中$c = \cos\theta$。$c$、$c^2$、$c^3$、$c^4$在$[0, \pi]$上的均值分别为$0$、$\frac12$、$0$、$\frac38$。因此
$$ (1 + 2c)(1 - c) = 1 + c - 2c^2 , \quad (1 + 2c)^2(1 - c) = 1 + 3c - 4c^3 , \quad (1 + 2c)^3(1 - c) = 1 + 5c + 6c^2 - 4c^3 - 8c^4 $$
的均值为$0$、$1$和$1 + 3 - 3 = 1$。由@cor:pewe-characters，$(\operatorname{tr} g)^k$的均值是$(\mathbb{C}^3)^{\otimes k}$中平凡表示的重数。对于$k = 2$，不变元素是内积，而对于$k = 3$，它是行列式。
:::

::: solution exr:wint-torus
这里$W$是平凡的，$\Phi$是空集，且$\rho = 0$。因此$A_\nu = e^\nu$，特征公式表明$\chi_V = e^\lambda$。每个$\lambda \in X^*(T)$都是主导的，所以不可约表示就是同态$e^\lambda \colon T \to U(1)$，每个$\lambda \in X^*(T)$对应一个。维数是空积$1$。
:::

::: solution exr:wint-su3-dimensions
由@eq:wint-su3-dimension：$\frac12 \cdot 4 \cdot 1 \cdot 5 = 10$，$\frac12 \cdot 3 \cdot 2 \cdot 5 = 15$和$\frac12 \cdot 3 \cdot 3 \cdot 6 = 27$。
:::

::: solution exr:wint-dominant-lists
*$SO(3)$.* $\lambda = l\alpha$带整数 $l \ge 0$（@ex:wint-lattices），和 $\dim = (l + \frac12)/\frac12 = 2l + 1$。

*$SO(4)$.* 正根是$\theta_1 - \theta_2$和$\theta_1 + \theta_2$（@prop:mtor-classical），$X^*(T)$由带$m_1, m_2 \in \mathbb{Z}$的$m_1\theta_1 + m_2\theta_2$组成。两个余根上的值分别是$m_1 - m_2$和$m_1 + m_2$。所以条件是$m_1 \ge |m_2|$，且$\dim = (m_1 - m_2 + 1)(m_1 + m_2 + 1)$，因为$\rho = \theta_1$的值为$1$和$1$。

*$U(2)$.* 整数 $m_1 \ge m_2$，带有 $\dim = m_1 - m_2 + 1$。
:::

::: solution exr:wint-fourth-moment
用@eq:wint-paths表示$k = 2$。对于$n \ge 2$，权重为$(2, 0, \dots)$和$(1, 1, 0, \dots)$，每个权重为$f^\lambda = 1$。因此平均值是$2$。对于$n = 1$，只有一个$(2)$，平均值是$1$。这与@exr:lhaa-unitary-moments一致。

设 $n \ge 2$。对于 $\lambda = 2\theta_1$，只有配对 $(1, k)$ 在 @eq:wint-un-dimension 中给出除 $1$ 以外的因数，且 $\dim V(\lambda) = \prod_{k=2}^n \frac{k + 1}{k - 1} = \frac{n(n + 1)}2$。这是 $\dim S^2\mathbb{C}^n$。对于 $\lambda = \theta_1 + \theta_2$，配对 $(1, k)$ 和 $(2, k)$ 具有 $k \ge 3$。
$$ \prod_{k=3}^n \frac{k}{k - 1} \cdot \prod_{k=3}^n \frac{k - 1}{k - 2} = \frac n2\,(n - 1) = \dim\Lambda^2\mathbb{C}^n . $$
这两个空间的最大权重分别为$2\theta_1$和$\theta_1 + \theta_2$。因此它们包含$V(2\theta_1)$和$V(\theta_1 + \theta_2)$，且由维数可知它们等于这两个空间。
:::

::: solution exr:wint-angle-densities
$Sp(1)$同构于$SU(2)$，而@ex:wint-so3给出$[0, \pi]$上的$\frac2\pi\sin^2t$。$SO(3)$在同一例中给出$[0, \pi]$上的$\frac1\pi(1 - \cos\theta)$。

$SO(4)$的正根是$\theta_1 \pm \theta_2$和$|1 - e^{-ix}|^2 = 4\sin^2\frac x2$。所以
$$ J = 16\sin^2\tfrac{\theta_1 - \theta_2}2\,\sin^2\tfrac{\theta_1 + \theta_2}2 = 4(\cos\theta_1 - \cos\theta_2)^2 . $$
韦伊群有$4$个元素。因此$(-\pi, \pi]^2$上的密度为$\frac14 \cdot \frac{1}{4\pi^2}J = \frac{1}{4\pi^2}(\cos\theta_1 - \cos\theta_2)^2$。这里角度对是在$W$作用下它的轨道中随机选取的。作为检验，环面上$(\cos\theta_1 - \cos\theta_2)^2$的平均值为$\frac12 + \frac12 = 1$。
:::

::: solution exr:wint-eight-eight
$V(1, 1)$关于$\nu$的权重是$(2, -1)$、$(-1, 2)$、$(1, 1)$、它们的相反数，以及出现两次的$(0, 0)$。我们加上$\mu + \rho = (2, 2)$后得到
$$ (4, 1), \; (1, 4), \; (3, 3), \; (0, 3), \; (3, 0), \; (1, 1), \; (2, 2) \text{ twice} . $$
其中两个的坐标含$0$，不给出任何东西。减去$\rho = (1, 1)$后，各部分为$V(3, 0)$、$V(0, 3)$、$V(2, 2)$、$V(0, 0)$以及两倍的$V(1, 1)$。维数为$10 + 10 + 27 + 1 + 8 + 8 = 64$。
:::

::: solution exr:wint-powers
设$e_1, \dots, e_n$为标准基。

$\Lambda^k\mathbb{C}^n$与$1 \le k \le n$的乘积。各乘积$e_{i_1} \wedge \dots \wedge e_{i_k}$的权重为$\theta_{i_1} + \dots + \theta_{i_k}$，其下标各不相同，每个只出现一次。群$S_n$在它们上传递作用，因此其中只有一个是主导权重，即$\theta_1 + \dots + \theta_k$。每个不可约部分都有一个主导权重。该主导权重只出现一次，所以只有一个部分。

$S^k\mathbb{C}^n$中次数为$k$、关于$e_i$的单项式的权重为$m_1\theta_1 + \dots + m_n\theta_n$，其中$m_i \ge 0$且$m_1 + \dots + m_n = k$，每个只出现一次。最大的一个是$k\theta_1$。所以$S^k\mathbb{C}^n$包含$V(k\theta_1)$。在首行为$(k, 0, \dots, 0)$的模式中，每一行为$(p, 0, \dots, 0)$，且首项满足$k \ge p_{n-1} \ge \dots \ge p_1 \ge 0$。相邻项之差是$n$个$\ge 0$的数，其和为$k$。所以共有$\binom{n + k - 1}k$个模式。这正是单项式的个数，因此$S^k\mathbb{C}^n = V(k\theta_1)$。
:::

::: solution exr:wint-sp2
由@prop:mtor-classical可知，正根为$\theta_1 - \theta_2$、$\theta_1 + \theta_2$、$2\theta_1$和$2\theta_2$。其和的一半为$\rho = 2\theta_1 + \theta_2$。我们用关于标准正交基$\theta_1, \theta_2$的标量积，它在$W$下不变。对于$\lambda + \rho = (\lambda_1 + 2, \lambda_2 + 1)$，四个商为
$$ \frac{\lambda_1 - \lambda_2 + 1}1 , \quad \frac{\lambda_1 + \lambda_2 + 3}3 , \quad \frac{\lambda_1 + 2}2 , \quad \frac{\lambda_2 + 1}1 . $$
乘积即为该公式。它给出$(1, 0)$对应$4$，$(1, 1)$对应$5$，$(2, 0)$对应$10$，$(2, 2)$对应$14$，$(2, 1)$对应$16$。第一个是$\mathbb{C}^4 = \mathbb{H}^2$，维数为$10$的是$\mathfrak{g}_{\mathbb{C}}$，其最大根为$2\theta_1$。
:::

::: solution exr:wint-so5-so4
这些群有相同的极大环面。对于$SO(5)$，正根是$\theta_1 \pm \theta_2$、$\theta_1$、$\theta_2$和$\rho = \frac12(3\theta_1 + \theta_2)$。维数公式给出$\lambda = \theta_1$对应$\frac21 \cdot \frac32 \cdot \frac53 \cdot 1 = 5$，$\theta_1 + \theta_2$对应$1 \cdot \frac42 \cdot \frac53 \cdot 3 = 10$。这些是$\mathbb{C}^5$和$\Lambda^2\mathbb{C}^5$的最大权重，所以$\mathbb{C}^5 = V(\theta_1)$和$\Lambda^2\mathbb{C}^5 = V(\theta_1 + \theta_2)$。

在$SO(4)$下有$\mathbb{C}^5 = \mathbb{C}^4 \oplus \mathbb{C}$，因此$5 = 4 + 1$。此外$\Lambda^2(\mathbb{C}^4 \oplus \mathbb{C}) = \Lambda^2\mathbb{C}^4 \oplus \mathbb{C}^4$。$\Lambda^2\mathbb{C}^4$的权重是$\pm\theta_1 \pm \theta_2$和两倍的$0$。对于$SO(4)$，$\theta_1 + \theta_2$和$\theta_1 - \theta_2$都是最大权重，且由@exr:wint-dominant-lists可知，这两个表示的维数均为$3$。所以$10 = 3 + 3 + 4$。
:::

::: solution exr:wint-zero-weight
设$\lambda = (a + b, b, 0)$，它是$U(3)$的一个权重。在$SU(3)$上它为$a\omega_1 + b\omega_2$。$U(3)$的一个权重$\mu$在$SU(3)$的环面上取值为$0$，当且仅当$\mu = (m, m, m)$，此时$3m = |\lambda| = a + 2b$。所以若$a - b$不能被$3$整除，则重数为$0$。

现在设$m = \frac13(a + 2b)$为整数，先设$a \ge b$。我们数行为$(a + b, b, 0)$、$(p, q)$、$(m)$、$p + q = 2m$的模式。条件是$a + b \ge p \ge b \ge q \ge 0$和$p \ge m \ge q$。当$p = 2m - q$时，这些都由$0 \le q \le b$推出：我们有$q \le b \le m$，所以$p \ge m \ge b$，而$p \le 2m \le a + b$，因为$a + b - 2m = \frac13(a - b) \ge 0$。所以共有$b + 1$个模式。$V(a, b)$的对偶是$V(b, a)$，其中权重$0$有相同的重数。所以一般地重数为$\min(a, b) + 1$。
:::

::: solution exr:wint-quotient-group
$G/Z$的表示与$G$的表示相同，只需使$Z$作用为恒等，且不变子空间相同。由舒尔引理，$z \in Z$在$V(\lambda)$上作用为一个数。由@cor:mtor-center有$Z \subseteq T$，而在权重为$\lambda$的向量上，这个数为$e^\lambda(z)$。所以条件是$Z$上的$e^\lambda = 1$。对于$SU(3)$的中心，这就是第9.3节检验中的第三个问题：$a - b$可被$3$整除。最小的例子维数为$1$、$8$、$10$、$10$和$27$。
:::

::: solution exr:wint-cartan-product
*第 1 部分。* 乘积的权重是权重$\kappa \le \lambda$与权重$\kappa' \le \mu$的和$\kappa + \kappa'$。所以它们全都$\le \lambda + \mu$，而$\lambda + \mu$只对$\kappa = \lambda$和$\kappa' = \mu$出现，重数为$1 \cdot 1$。一个部分的最高权重$\nu$是乘积的权重，所以$\nu \le \lambda + \mu$。权重为$\lambda + \mu$的向量位于一个部分中。该部分的最高权重为$\ge \lambda + \mu$，所以它是$\lambda + \mu$。每个部分$V(\lambda + \mu)$都用到这个权重，所以只有一个部分。

*第 2 部分。* 平凡表示的重数为$\int \chi_\lambda\chi_\mu \, dg = \int \overline{\chi_{V(\lambda)^*}}\,\chi_\mu \, dg$。由@cor:pewe-characters可知，若$V(\mu) \cong V(\lambda)^*$，则它为$1$，否则为$0$。由第9.5节可知，第一种情况意味着$\mu$是$-\lambda$轨道的支配元素。
:::

::: solution exr:wint-multiplicity
记$m(\kappa) = \dim V(\lambda)_\kappa$。函数$\chi_\lambda A_{\mu + \rho} = \sum_\nu n_\nu A_{\nu + \rho}$是交错的，且由@lem:wint-alternating可知，$n_\nu$是它在$e^{\nu + \rho}$处的系数。乘积为$\sum_{w, \kappa} \det(w)\,m(\kappa)\,e^{\kappa + w(\mu + \rho)}$。所以
$$ n_\nu = \sum_{w \in W} \det(w)\,m\big( \nu + \rho - w(\mu + \rho) \big) = \sum_{w \in W} \det(w)\,m\big( w^{-1}(\nu + \rho) - (\mu + \rho) \big) , $$
因为$W$保持重数。现在把$w$改写为$w^{-1}$，两者的行列式相同。

如果所有$\mu + \kappa$都是支配的，那么在@eq:wint-tensor中每一项$A_{\mu + \kappa + \rho}$都属于一个支配权重，不同的$\kappa$给出不同的支配权重。所以$n_{\mu + \kappa} = m(\kappa)$。
:::

::: solution exr:wint-permutations
*第 1 部分。* 对于$n \ge k$，@eq:wint-paths中的权重恰好是$k$的所有分拆，因为$k$的分拆至多有$k$个部分。考虑所有数的分拆组成的有限形式和。设$U\lambda$是如下分拆之和：从$\lambda$的某个部分加上$1$得到的分拆，其中允许新增一个部分$1$。设$D\lambda$是如下分拆之和：从某个部分减去$1$得到的分拆。那么$U^k(0) = \sum_{|\lambda| = k} f^\lambda\lambda$。

比较$DU\lambda$和$UD\lambda$。如果$\mu \ne \lambda$出现在其中之一，那么$\mu$是由$\lambda$在一个部分加上$1$、从另一个部分减去$1$得到的。令$e_i$为在位置$i$处为$1$、其余位置为$0$的序列，于是有$\mu = \lambda + e_i - e_j$，其中$i \ne j$。两步的两种次序都只经过分拆。因为若$\lambda + e_i$不是分拆，则$\lambda_{i-1} = \lambda_i$，而$\mu$中第$i$个项会大于第$i - 1$个项。若$\lambda - e_j$不是分拆，则$\lambda_{j+1} = \lambda_j$，而$\mu$中第$j + 1$个项会大于第$j$个项。所以每个$\mu \ne \lambda$在两个和中的系数都是$1$。$\lambda$在$DU\lambda$中的系数是可加$1$的位置数。若$\lambda$的正部分有$r$个不同的值，则这个数是$r + 1$：在每个值的第一个部分处，以及作为新部分处。$UD\lambda$中的系数为$r$：在每个值的最后一个部分处。所以$DU - UD = 1$。

由归纳法得$DU^k = U^kD + kU^{k-1}$。由于$D(0) = 0$，我们得到$DU^k(0) = kU^{k-1}(0)$和$D^kU^k(0) = k!\,(0)$。把分拆取为正交规范基。那么$D$是$U$的转置，并且
$$ \sum_{|\lambda| = k} (f^\lambda)^2 = \langle U^k(0), U^k(0) \rangle = \langle (0), D^kU^k(0) \rangle = k! . $$

*第 2 部分。* 对于$k = n + 1$，$k$的分拆中只有一个有超过$n$个部分，即$(1, \dots, 1)$，且对它$f^\lambda = 1$。所以和为$k! - 1$。这与Rains的定理一致：只有恒等元有长度为$k$的递增子序列。

*第 3 部分。* 映射$U(1) \times SU(2) \to U(2)$，$(c, u) \mapsto cu$，是满同态，所以它把乘积的 Haar 测度变为$U(2)$的 Haar 测度。由于$|\operatorname{tr} cu| = |\operatorname{tr} u|$且$\operatorname{tr} u$为实数，所以$M_k(2) = \int_{SU(2)} (\operatorname{tr} u)^{2k} \, du$。由@exr:sutw-catalan可知，这就是 Catalan 数。
:::

::: solution exr:wint-power-traces
*第一部分.* 在$T$上，我们有$p_j = \sum_i e^{j\theta_i}$。群$W$作用在$\theta_i$上，因此$p_jA_\rho = \sum_{w, i} \det(w)\,e^{w\rho + jw\theta_i} = \sum_i A_{\rho + j\theta_i}$。如同@prop:wint-schur的证明中那样，我们可以对$\rho$取$\delta = (n - 1, \dots, 1, 0)$。在$\delta + j\theta_i$中，元素$n - i$被替换为$n - i + j$。若$n - i + j \le n - 1$，则该数也是另一个元素，一个对换固定了这个向量，交替和为$0$。若$n - i + j \ge n$，则所有元素互不相同，和为$\pm A_\nu$，其中$\nu$的元素按降序排列。对于不同的$i$，$\nu$各不相同，因为$\delta$中值恰为$n - i$的那个元素恰好缺失。条件$i \le j$对$\min(j, n)$个$i$成立。因此由@lem:wint-alternating
$$ \int_{U(n)} |p_j|^2 \, dg = \frac{1}{|W|}\int_T |p_jA_\rho|^2 \, dt = \min(j, n) . $$

*第二部分.* 对$c \in U(1)$，我们有$p_j(cg) = c^jp_j(g)$。所以$p_j\overline{p_k}$的均值$m$满足$m = c^{j - k}m$，对所有$c \in U(1)$成立；当$j \ne k$时，有$m = 0$。

*第三部分.* $Z$的密度是$\frac1\pi e^{-|z|^2}$。在极坐标下，令$s = |z|^2$，则$|Z|^{2k}$的均值为$\int_0^\infty s^ke^{-s} \, ds = k!$。由@exr:wint-permutations的第一部分，当$n \ge k$时，它等于$M_k(n)$。
:::

::: solution exr:wint-count
共有$292$个。函数`Count`（位于`examples/G12/weyl`）遍历所有满足$\frac12(a + 1)(b + 1)(a + b + 2) \le 1000$的数对$(a, b)$。维数随$a$和$b$增长，因此搜索结束。对于边界$100$，这个数为$50$。
:::

::: solution exr:wint-even
如果$a$或$b$是奇数，那么$a + 1$或$b + 1$是偶数。如果两者都是偶数，那么$a + b + 2$是偶数。

```lean
import Mathlib.Algebra.Group.Nat.Even
import Mathlib.Tactic.Tauto

example (a b : ℕ) : Even ((a + 1) * (b + 1) * (a + b + 2)) := by
  have h : Even 2 := ⟨1, rfl⟩
  simp only [Nat.even_mul, Nat.even_add, Nat.not_even_one, h]
  tauto
```
:::

---
title: 魏尔斯特拉斯函数
---

椭圆函数至少需要阶数$2$。最简单的选择是在每个格点处有一个二阶极点，主部为$1/(z - \omega)^2$，且无留数。求和$\sum_\omega (z - \omega)^{-2}$不收敛，但加入一个小修正后即可收敛。整个过程中，$\Lambda$是一个格，$h$是@eq:ell-height的个数，$\sum'$表示对$\omega \in \Lambda \setminus \{ 0 \}$的求和。

## 格点求和

::: proposition prop:ell-lattice-sum (格点级数的收敛性)
级数$\sum'_{\omega \in \Lambda} |\omega|^{-s}$在$s > 2$时收敛，在$s \le 2$时发散。对于$s > 2$和$N \ge 1$，
$$ \sum_{\max(|m|, |n|) > N} |m \omega_1 + n \omega_2|^{-s} \le \frac{8}{(s - 2) \, h^s N^{s - 2}} . $$ {#eq:ell-tail}
:::

::: proof
将格点分成环：环$k \ge 1$包含$8k$个点$m \omega_1 + n \omega_2$，满足$\max(|m|, |n|) = k$。在环$k$上，由@lem:ell-lattice-bound得$|\omega| \ge h k$，且$|\omega| \le k (|\omega_1| + |\omega_2|) = C k$。因此环$k$的贡献介于$8k (C k)^{-s}$与$8k (h k)^{-s}$之间。级数$k^{1 - s}$收敛当且仅当$s > 2$。对余项，有$\sum_{k > N} k^{1-s} \le \int_N^\infty x^{1 - s} \, dx = \frac{N^{2 - s}}{s - 2}$，从而得到@eq:ell-tail。
:::

::: lean prop:ell-lattice-sum
:::

## 定义

::: definition def:ell-wp (魏尔斯特拉斯函数)
格$\Lambda$的**Weierstrass ℘-函数**定义为
$$ \wp(z) = \frac{1}{z^2} + {\sum_{\omega \in \Lambda}}' \left( \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} \right) . $$ {#eq:ell-wp}
当需要指明格时，我们写作$\wp(z; \Lambda)$。
:::

::: lean def:ell-wp
:::

减去的常数$1/\omega^2$使各项变小。对于$|\omega| \ge 2|z|$，
$$ \left| \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} \right| = \frac{|z| \, |2\omega - z|}{|\omega|^2 \, |z - \omega|^2} \le \frac{|z| \cdot \frac52 |\omega|}{|\omega|^2 \cdot \frac14 |\omega|^2} = \frac{10 |z|}{|\omega|^3} . $$ {#eq:ell-wp-term}
固定$R > 0$。只有有限个$\omega$满足$|\omega| < 2R$。对其余的项，@eq:ell-wp-term用$10R / |\omega|^3$给出$\bar D(0, R)$上各项的界，由@prop:ell-lattice-sum知这些界之和有限。由 M 判别法（@prop:nsp-m-test），去掉有限项后的级数在$\bar D(0, R)$上一致收敛到一个全纯函数（@thm:cif-weierstrass）。被去掉的有限项是以相应格点为二阶极点的有理函数。

所以$\wp$在$\mathbb{C}$上是亚纯的。它在每个格点处有二阶极点，主部为$(z - \omega)^{-2}$，且没有其他极点。由同一定理，我们可以逐项求导：
$$ \wp'(z) = -2 \sum_{\omega \in \Lambda} \frac{1}{(z - \omega)^3} , $$ {#eq:ell-wp-prime}
其中求和现在遍历所有$\Lambda$，且由@prop:ell-lattice-sum可知绝对收敛。

## 周期性

::: theorem thm:ell-wp-elliptic (℘ 是椭圆函数)
函数$\wp$是关于$\Lambda$的偶函数且为椭圆函数，阶数为$2$。其导函数$\wp'$是关于$\Lambda$的奇函数且为椭圆函数，阶数为$3$。
:::

::: proof
映射 $\omega \mapsto -\omega$是$\Lambda \setminus \{ 0 \}$的一个双射，且级数 @eq:ell-wp绝对收敛，因此其项可以重新排列。将 $z$替换为 $-z$，将 $\omega$替换为 $-\omega$后，每一项变为自身，因为 $(-z + \omega)^2 = (z - \omega)^2$。所以 $\wp(-z) = \wp(z)$，求导得到 $\wp'(-z) = -\wp'(z)$。

映射$\omega \mapsto \omega - \omega_1$是$\Lambda$的双射，因此由@eq:ell-wp-prime得$\wp'(z + \omega_1) = \wp'(z)$。同理，$\wp'(z + \omega_2) = \wp'(z)$，所以$\wp'$是椭圆函数。

于是$\wp(z + \omega_1) - \wp(z)$在连通集$\mathbb{C} \setminus \Lambda$上的导数为$0$，所以它是常数$c$。在$z = -\omega_1/2$处（该点不是格点），我们得到$c = \wp(\omega_1/2) - \wp(-\omega_1/2) = 0$，因为$\wp$是偶函数。$\omega_2$同理。在每个基本平行四边形中，$\wp$有一个二阶极点，$\wp'$有一个三阶极点，因此它们的阶数分别为$2$和$3$。
:::

::: lean thm:ell-wp-elliptic
:::

@fig:ell-wp-real在$\mathbb{Z} + \mathbb{Z} i$格的两个水平线上显示$\wp$。在实轴上$\wp$取实值，因为格在复共轭下对称，所以$\wp(\bar z) = \overline{\wp(z)}$。在直线$\operatorname{Im} z = \frac12$上它也取实值，因为由周期性有$\overline{\wp(x + \frac{i}{2})} = \wp(x - \frac{i}{2}) = \wp(x + \frac{i}{2})$。

::: figure fig:ell-wp-real {fig=n5-ell-wp-real width=1}
格点$\mathbb{Z} + \mathbb{Z} i$的函数$\wp$。左图：在$(0, 1)$上，它从$+\infty$下降到$e_1 = \wp(\frac12) \approx 6.8752$，再上升。右图：在通过$\frac{i}{2}$的直线上，它从$e_3 = \wp(\frac{i}{2}) = -e_1$上升到$e_2 = \wp(\frac{1 + i}{2}) = 0$，再回落。
:::

图中$e_1$、$e_2$、$e_3$是三个半周期$\frac{\omega_1}{2}$、$\frac{\omega_1 + \omega_2}{2}$、$\frac{\omega_2}{2}$上$\wp$的值，它们在@sec:ell-differential-equation中起核心作用。@fig:ell-wp-levels展示了一个斜晶格的基本平行四边形上的$|\wp|$。由@thm:ell-zeros-poles知，$\wp$在此处有两个零点（计重数）。由于$\wp$是偶函数，这些零点关于$\Lambda$对称，即为$z_0$和$-z_0$。

::: figure fig:ell-wp-levels {fig=n5-ell-wp-levels width=0.6}
$\log |\wp|$的等值线在以$s\omega_1 + t\omega_2$和$|s|, |t| \le \frac12$为顶点的平行四边形上，基底为$1$和$0.4 + 1.1i$。双极点位于$0$，两个零点位于$\pm z_0$。在三个半周期（空心）处为$\wp' = 0$。
:::

## 艾森斯坦级数与洛朗级数

::: definition def:ell-eisenstein (艾森斯坦级数)
对于整数$k \ge 3$，格$\Lambda$的权为$k$的**艾森斯坦级数**是
$$ G_k(\Lambda) = {\sum_{\omega \in \Lambda}}' \frac{1}{\omega^k} . $$ {#eq:ell-eisenstein}
:::

::: lean def:ell-eisenstein
:::

由@prop:ell-lattice-sum知级数绝对收敛。当$k$为奇数时，$\omega$与$-\omega$对应的项相互抵消，因此$G_k = 0$。尺度变换使级数乘以一个幂：$G_k(c\Lambda) = c^{-k} G_k(\Lambda)$，其中$c \ne 0$。

::: proposition prop:ell-wp-laurent (℘ 的洛朗级数)
设$r = \min \{ |\omega| : \omega \in \Lambda, \omega \ne 0 \}$。当$0 < |z| < r$时，
$$ \wp(z) = \frac{1}{z^2} + \sum_{n = 1}^{\infty} (2n + 1) \, G_{2n + 2} \, z^{2n} = \frac{1}{z^2} + 3 G_4 z^2 + 5 G_6 z^4 + 7 G_8 z^6 + \cdots . $$ {#eq:ell-wp-laurent}
:::

::: proof
当$|z| < |\omega|$时，由几何级数得$\frac{1}{(1 - u)^2} = \sum_{k \ge 0} (k + 1) u^k$，其中$u = z/\omega$，所以
$$ \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} = \frac{1}{\omega^2} \left( \frac{1}{(1 - z/\omega)^2} - 1 \right) = \sum_{k = 1}^{\infty} (k + 1) \frac{z^k}{\omega^{k + 2}} . $$
固定$z$，满足$|z| = \rho < r$。二重级数$\sum'_\omega \sum_k (k + 1) \rho^k |\omega|^{-k-2}$收敛。事实上，当$k \ge 1$时$|\omega|^{-k-2} \le r^{-k+1} |\omega|^{-3}$，而$\sum_k (k + 1)(\rho/r)^k$和$\sum'_\omega |\omega|^{-3}$都收敛。因此可以先对$\omega$求和，得到$z^k$的系数为$(k + 1) G_{k + 2}$。奇数$k$的项为零，因为此时$G_{k + 2} = 0$。
:::

::: lean prop:ell-wp-laurent
:::

级数的常数项是$0$。这确定了@cor:ell-same-poles留出的加法常数：$\wp$是唯一具有主部$(z - \omega)^{-2}$且满足$\wp(z) - z^{-2} \to 0$为$z \to 0$的椭圆函数。

::: check chk:ell-wp
(a) 写出$\wp'$在$0$处的洛朗级数，保留到含$z^3$的项。(b) 证明当$i\Lambda = \Lambda$时$\wp(iz; \Lambda) = -\wp(z; \Lambda)$，正如正方形格的情形。由此推出@fig:ell-wp-real中的$G_6(\mathbb{Z} + \mathbb{Z} i) = 0$和$e_2 = 0$。
:::

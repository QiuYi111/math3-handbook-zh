---
title: 计数理想
---

在@sec:dzet-opening中，每个$\mathbb{Z}[i]$的理想都是一个格点，最多相差四个单位。在一般域中有两点不同。理想不一定是主理想，而且单位可以有无穷多个。取逆类中的理想可以解决第一个问题。对于第二个问题，我们需要一个体，其中每个族恰好含一个生成元，狄利克雷单位定理给出了它。

设$K$为一个次数为$n$、签名为$(r_1, r_2)$的数量域，且设$r = r_1 + r_2 - 1$。如同第7章所述，令$e_i = 1$表示$i \leq r_1$，令$e_i = 2$表示$r_1 < i \leq r_1 + r_2$。我们将$\mathbb{R}^n = \mathbb{R}^{r_1} \times \mathbb{C}^{r_2}$中的点表示为$x = (x_1, \dots, x_{r_1+r_2})$，其中$x_i$在$i \leq r_1$时为实数，在$i > r_1$时为复数。定义
$$ \mathcal{N}(x) = \prod_{i=1}^{r_1+r_2} \lvert x_i \rvert^{e_i} . $$
对$\alpha \in K$，由@eq:geon-norm有$\mathcal{N}(j_K(\alpha)) = \lvert\operatorname{N}(\alpha)\rvert$。元素$\alpha \in K$按$\alpha x = (\sigma_1(\alpha)x_1, \dots, \sigma_{r_1+r_2}(\alpha)x_{r_1+r_2})$作用在$\mathbb{R}^n$上。于是$j_K(\alpha\beta) = \alpha\,j_K(\beta)$。

## 单位的锥

选取基本单位$\varepsilon_1, \dots, \varepsilon_r$（@cor:unth-fundamental），令$v_k = \operatorname{Log}_K(\varepsilon_k)$。这些向量是超平面$H$的一组基，该超平面由坐标和为$0$的向量组成。向量$e = (e_1, \dots, e_{r_1+r_2})$的坐标和为$n \neq 0$。所以$e, v_1, \dots, v_r$是$\mathbb{R}^{r+1}$的一组基。若$\mathcal{N}(x) \neq 0$，则没有$x_i$等于$0$，并且有唯一的写法
$$ (e_1\log\lvert x_1\rvert, \dots, e_{r+1}\log\lvert x_{r+1}\rvert) = \frac{\log\mathcal{N}(x)}{n}\,e + c_1(x)v_1 + \dots + c_r(x)v_r . $$ {#eq:dzet-log-coordinates}
$e$的系数是对的，因为左边的坐标之和为$\log\mathcal{N}(x)$。现在令
$$ F = \{ x \in \mathbb{R}^n : \mathcal{N}(x) \neq 0 \text{ and } 0 \leq c_k(x) < 1 \text{ for } k = 1, \dots, r \} . $$

::: lemma lem:dzet-cone (单位的锥)
1. 若$\mathcal{N}(x) \neq 0$，则$ux \in F$恰好对$w_K$个单位$u \in \mathcal{O}_K^{\times}$成立。
2. 对$t > 0$，有$tF = F$。
3. 集合$F_1 = \{ x \in F : \mathcal{N}(x) \leq 1 \}$有界，具有利普希茨边界，其体积为
$$ v(F_1) = 2^{r_1}\pi^{r_2}R_K . $$
:::

::: proof
*第一部分.* 每个单位都以一种方式与$u = \zeta\varepsilon_1^{k_1}\cdots\varepsilon_r^{k_r}$和整数$\zeta \in \mu_K$及$k_i$相关联。乘以$u$不会改变$\mathcal{N}(x)$，且它会将$\operatorname{Log}_K(u) = k_1v_1 + \dots + k_rv_r$加到@eq:dzet-log-coordinates的左侧。因此，$c_i(ux) = c_i(x) + k_i$。对于所有$i$，存在唯一一个$k_1, \dots, k_r$与$0 \leq c_i(ux) < 1$的组合，而$\zeta$是自由的。这得到$w_K$个单位。

*第二部分。* 乘以$t$在@eq:dzet-log-coordinates的左边加上$(\log t)e$。所以$c_i(tx) = c_i(x)$。

*第三部分，坐标。* 对$c \in \mathbb{R}^r$，令$E_i(c) = \prod_{k=1}^{r} \lvert\sigma_i(\varepsilon_k)\rvert^{c_k} > 0$。$\sum c_kv_k$的第$i$个坐标是$e_i\log E_i(c)$。所以$x \in F_1$表示对所有$i$都有$\lvert x_i\rvert = \rho E_i(c)$，其中$0 < \rho \leq 1$，$c \in [0,1)^r$，$\rho^n = \mathcal{N}(x)$。剩下的是每个实坐标的一个符号和每个复坐标的一个角。给定一组符号$\eta = (\eta_1, \dots, \eta_{r_1})$，令
$$ \Phi_\eta(\rho, c, \theta) = \bigl(\eta_1\rho E_1(c), \dots, \eta_{r_1}\rho E_{r_1}(c), \ \rho E_{r_1+1}(c)e^{2\pi i\theta_1}, \dots, \rho E_{r_1+r_2}(c)e^{2\pi i\theta_{r_2}}\bigr) . $$
这取决于$1 + r + r_2 = n$个实变量。映射$\Phi_\eta$在整个$\mathbb{R}^n$上有定义且光滑。集合$F_1$是$2^{r_1}$个两两不交的集合的并。
$$ F_\eta = \{ \Phi_\eta(\rho, c, \theta) : 0 < \rho \leq 1, \ c \in [0,1)^r, \ \theta \in [0,1)^{r_2} \} . $$

*第三部分，雅可比行列式。* 设$y_i = \rho E_i(c)$和$l_i = e_i\log y_i$。向量$l$等于$(\log\rho)e + \sum c_kv_k$。所以它对$\log\rho, c_1, \dots, c_r$的导数是列分别为$e, v_1, \dots, v_r$的矩阵。把所有行加到最后一行，它变成$(n, 0, \dots, 0)$，行列式等于$n$乘一个$r \times r$行列式，后者的绝对值为$R_K$（@def:unth-regulator）。因为$dl_i = e_i\,dy_i/y_i$且$d(\log\rho) = d\rho/\rho$，我们得到
$$ \left\lvert\det\frac{\partial(y_1, \dots, y_{r+1})}{\partial(\rho, c_1, \dots, c_r)}\right\rvert = \frac{y_1 \cdots y_{r+1}}{2^{r_2}} \cdot \frac{nR_K}{\rho} . $$
在极坐标系中，角度为$2\pi\theta_j$时，每个复坐标对应的面积元素为$2\pi y_i\,dy_i\,d\theta_j$。因此，$\Phi_\eta$的雅可比行列式的绝对值为
$$ (2\pi)^{r_2} \cdot \frac{\prod_i y_i^{e_i}}{2^{r_2}} \cdot \frac{nR_K}{\rho} = \pi^{r_2}nR_K\rho^{n-1} , $$ {#eq:dzet-jacobian}
因为$\prod_i y_i^{e_i} = \rho^n$。当$\rho > 0$时，它不为$0$。

*第三部分，边界。* 设$W = [0,1]^n$。映射$\Phi_\eta$在内部$W^\circ$上是一一的：点$x$决定$\rho$，再决定$c_k$，再决定$\theta_j$。由逆函数定理（N2，@thm:inverse-function），集合$\Phi_\eta(W^\circ)$是开集，并且属于$F_\eta$。集合$\Phi_\eta(W)$是紧集，包含$F_\eta$。所以$F_\eta$有界，其边界在$\Phi_\eta(W \setminus W^\circ)$中。它是$W$中$2n$个面的像的并。每个面都是$n - 1$维立方体。在$W$上，$\Phi_\eta$的导数有界，$W$是凸的，所以$\Phi_\eta$在那里是利普希茨映射。因此$F_\eta$有利普希茨边界。$F_1$的边界包含在$F_\eta$各边界的并中，所以$F_1$也有利普希茨边界。

*第三部分，体积。* 集合$F_\eta$和$\Phi_\eta(W)$只相差一个零内容集。由变量替换（N2，@cor:cov-boundary）和@eq:dzet-jacobian
$$ v(F_\eta) = v(\Phi_\eta(W)) = \int_W \pi^{r_2}nR_K\rho^{n-1} = \pi^{r_2}R_K . $$
符号共有$2^{r_1}$种选法。
:::

::: lean lem:dzet-cone
:::

集合$F_1$会接近$0$，而在那里对数不是利普希茨映射。坐标$\rho$避开了这一点，因为$\Phi_\eta$在$\rho = 0$处也光滑。

::: example ex:dzet-cones (三个圆锥体)
1. 当$K = \mathbb{Q}$时，我们有$r = 0$，而$F_1$是去掉$0$后的$[-1, 1]$。它的体积是$2 = 2^1\pi^0 \cdot 1$。
2. 对虚二次域，仍有$r = 0$，且$F_1$是去掉圆心的单位圆盘，面积为$\pi$。
3. 当$K = \mathbb{Q}(\sqrt2)$且$\varepsilon = 1 + \sqrt2$时，集合$F$由两对相对的扇形组成（@fig:dzet-cone）。我们有$v_1 = (\log\varepsilon, -\log\varepsilon)$，所以$x \in F$表示$\log\lvert x_1/x_2\rvert = 2c\log\varepsilon$，其中$0 \leq c < 1$。即$1 \leq \lvert x_1/x_2\rvert < \varepsilon^2$。满足$\lvert x_1x_2\rvert \leq 1$的部分面积为$4\log\varepsilon = 3.52\ldots$。
:::

::: figure fig:dzet-cone {fig=t2-dzet-cone width=0.7}
$\mathbb{Q}(\sqrt2)$的锥$F$与格$j_K(\mathbb{Z}[\sqrt2])$。颜色较深的部分是$F_1$，位于双曲线$x_1x_2 = \pm1$之间。标出的点是$\pm\alpha$以及同一理想$(\alpha)$的其他元素，这里$\alpha = 3 + \sqrt2$。其中恰有两个点，即$\alpha$和$-\alpha$，位于$F$中。
:::

## 一个类的理想个数

::: definition def:dzet-counting-function (理想计数函数)
对数域$K$和实数$X > 0$，令$I_K(X)$为$\mathcal{O}_K$中满足$\operatorname{N}\mathfrak{a} \leq X$的非零理想$\mathfrak{a}$的个数。函数$I_K$是$K$的**理想计数函数**。对理想类$C$，令$I_C(X)$为其中属于$C$的那些理想的个数。
:::

::: lean def:dzet-counting-function
:::

由@prop:idfn-finite，这些数是有限的。我们令
$$ \kappa_K = \frac{2^{r_1}(2\pi)^{r_2}R_K}{w_K\sqrt{\lvert d_K\rvert}} . $$ {#eq:dzet-kappa}

::: theorem thm:dzet-ideal-count (理想的数量) {lean="none: Mathlib has the limit, but not the error term"}
设$K$是次数为$n$的数域。存在常数$A$，使得对$K$的每个理想类$C$和所有$X \geq 1$，
$$ \lvert I_C(X) - \kappa_KX \rvert \leq A\,X^{1 - 1/n} . $$
所以 $\lvert I_K(X) - h_K\kappa_KX \rvert \leq h_KA\,X^{1-1/n}$。
:::

::: proof
在类$C^{-1}$中选取$\mathcal{O}_K$的一个理想$\mathfrak{b} \neq 0$。若$\mathfrak{a}$是$C$中满足$\operatorname{N}\mathfrak{a} \leq X$的理想，则$\mathfrak{a}\mathfrak{b} = (\alpha)$是主理想，其中$\alpha \in \mathfrak{b}$且$\lvert\operatorname{N}(\alpha)\rvert \leq X\operatorname{N}\mathfrak{b}$。反之，若$\alpha \neq 0$在$\mathfrak{b}$中且具有这样的范数，则$\mathfrak{b}$整除$(\alpha)$，而$\mathfrak{a} = (\alpha)\mathfrak{b}^{-1}$是这类理想。所以$I_C(X)$就是满足$\lvert\operatorname{N}(\alpha)\rvert \leq X\operatorname{N}\mathfrak{b}$的非零主理想$(\alpha) \subseteq \mathfrak{b}$的个数。

$(\alpha)$的生成元是满足$u \in \mathcal{O}_K^{\times}$的元素$u\alpha$。由@lem:dzet-cone的第一部分，其中恰有$w_K$个满足$j_K(u\alpha) \in F$。因此
$$ w_K\,I_C(X) = \#\{ \alpha \in \mathfrak{b} : j_K(\alpha) \in F \text{ and } \mathcal{N}(j_K(\alpha)) \leq X\operatorname{N}\mathfrak{b} \} . $$
设$t = (X\operatorname{N}\mathfrak{b})^{1/n}$。则$t \geq 1$。由于$\mathcal{N}(tx) = t^n\mathcal{N}(x)$且$tF = F$，右边的集合是$j_K(\mathfrak{b}) \cap tF_1$。现在@thm:dzet-lattice-count适用于$F_1$和格$j_K(\mathfrak{b})$，其共体积为$2^{-r_2}\sqrt{\lvert d_K\rvert}\operatorname{N}\mathfrak{b}$（@thm:geon-covolume）。主项是
$$ \frac{2^{r_1}\pi^{r_2}R_K}{2^{-r_2}\sqrt{\lvert d_K\rvert}\operatorname{N}\mathfrak{b}} \cdot X\operatorname{N}\mathfrak{b} = w_K\kappa_KX . $$
误差至多是某常数乘以$t^{n-1} = (X\operatorname{N}\mathfrak{b})^{1-1/n}$。我们除以$w_K$。类只有有限多个（@thm:fcls-finite），所以同一个常数$A$对所有类都够用。最后的结论是对这$h_K$个类的求和。
:::

主项与类无关。所以取极限时，这$h_K$个类各自含有的理想比例相同。

::: example ex:dzet-cbrt2-count ($\mathbb{Z}[\sqrt[3]2]$的理想)
设$K = \mathbb{Q}(\sqrt[3]2)$。这里$r_1 = r_2 = 1$，$w_K = 2$，$d_K = -108$，$R_K = 1.347\ldots$（@ex:unth-pure-cubics），且$h_K = 1$。所以$\kappa_K = 2\pi \cdot 1.347\ldots/\sqrt{108} = 0.8146\ldots$。计算机算出范数不超过$X$的理想个数：

| $X$ | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ |
| --- | --- | --- | --- | --- | --- |
| $I_K(X)$ | $9$ | $82$ | $820$ | $8144$ | $81471$ |
| $0.8146\ldots \cdot X$ | $8.1\ldots$ | $81.4\ldots$ | $814.6\ldots$ | $8146.2\ldots$ | $81462.4\ldots$ |

该定理给出的误差是$X^{2/3}$的量级。对所有$X \leq 10^5$，差值至多为$89$，而$(10^5)^{2/3} = 2154.4\ldots$。@fig:dzet-ideals展示了开头部分。
:::

::: figure fig:dzet-ideals {fig=t2-dzet-ideals width=0.85}
对$X \leq 60$，$\mathbb{Z}[\sqrt[3]2]$中范数不超过$X$的理想个数，以及直线$0.8146X$。在$X$处的阶梯高度是范数为$X$的理想个数。
:::

计数不需要列出理想。一个依次加入素理想的筛法，能一次求出所有$m \leq X$的范数为$m$的理想个数$a_m$。

::: algorithm alg:dzet-ideal-count (每个范数对应的理想个数) {lean="none: the specification of the algorithm is the count of the ideals of bounded norm with its error term, and the Lean statement leaves the error term out"}
输入：首一不可约多项式$f \in \mathbb{Z}[x]$，其根为$a$，使得$\mathbb{Z}[a]$是$K = \mathbb{Q}(a)$的整数环；以及整数$X \geq 1$。输出：范数为$1, \dots, X$的理想个数$a_1, \dots, a_X$。

```go file=examples/T2/zeta/zeta.go region=ideals
// Ideals returns a list a in which a[m] is the number of ideals of norm m
// for 1 <= m <= x, in the ring Z[a] = O_K given by the root a of f.
func Ideals(f splitting.Poly, x int64) []int64 {
    a := make([]int64, x+1)
    a[1] = 1 // the ideal (1)
    for p := int64(2); p <= x; p++ {
        if !Prime(p) {
            continue
        }
        for _, q := range norms(f, p, x) {
            for m := int64(1); q*m <= x; m++ {
                a[q*m] += a[m]
            }
        }
    }
    return a
}
```
:::

由@thm:ramk-kummer-dedekind，列表`norms`对每个满足$\operatorname{N}\mathfrak{p} \leq X$的、在$p$上的素理想$\mathfrak{p}$，都包含$\operatorname{N}\mathfrak{p}$。在处理范数为$q$的$\mathfrak{p}$的步骤之前，令$a_m$为范数是$m$且为更早素理想之积的理想个数。可能含$\mathfrak{p}$的理想，要么不含它，要么是$\mathfrak{p}$乘这样的理想。所以$qm$处的新数是原来的数加上$m$处的新数。循环按$m$递增的顺序进行，所以用到时$m$处的数已经是新的。

::: check chk:dzet-ideals
1. 对$\mathbb{Q}(\sqrt{-5})$计算$\kappa_K$。范数不超过$1000$的理想中，$\mathbb{Z}[\sqrt{-5}]$大约有多少个？其中有多少个是主理想？
2. 用关于$\lvert x_1/x_2\rvert$的条件来描述$\mathbb{Q}(\sqrt5)$的集合$F$。
3. 为什么@thm:dzet-ideal-count的证明要除以$w_K$？
:::

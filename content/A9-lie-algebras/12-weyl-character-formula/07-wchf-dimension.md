---
title: 韦伊维数公式
---

$L(\lambda)$的维数是其特征式系数之和。所以我们希望在特征公式中对所有$\mu$令$e^\mu = 1$。但此时两个交错和都变成$0$，因为$W$中符号为$+$的元素和符号为$-$的元素一样多。我们沿$\rho$的方向逼近这一点。

::: theorem thm:wchf-dimension (韦伊（Weyl）维数公式) {lean="none: needs the Weyl character formula, which Mathlib does not have"}
设 $\lambda \in \Lambda^+$。则
$$ \dim L(\lambda) = \prod_{\alpha \in \Phi^+} \frac{(\lambda + \rho, \alpha)}{(\rho, \alpha)} = \prod_{\alpha \in \Phi^+} \frac{\langle\lambda + \rho, \alpha\rangle}{\langle\rho, \alpha\rangle} . $$ {#eq:wchf-dimension}
:::

::: proof
这就是**韦伊维数公式**。计划是把$e^\mu$换成数$e^{t(\mu, \rho)}$。由于这个特殊的选择，由分母恒等式，两个交错和都是乘积。然后令$t \to 0$。

*两个同态。* 对$\nu \in E$和$t \in \mathbb{R}$，设$\psi_{\nu,t} : \mathbb{Z}[\tfrac12\Lambda] \to \mathbb{R}$是环同态，满足$\psi_{\nu,t}(e^\mu) = e^{t(\mu, \nu)}$，现在右边是指数函数的值。它存在，因为$e^{t(\mu + \mu', \nu)} = e^{t(\mu, \nu)}e^{t(\mu', \nu)}$。令$\nu \in \Lambda$。这个型在$W$下不变，且$\varepsilon(w) = \varepsilon(w^{-1})$。所以
$$ \psi_{\rho,t}(A_\nu) = \sum_{w \in W} \varepsilon(w)e^{t(w\nu, \rho)} = \sum_{w \in W} \varepsilon(w^{-1})e^{t(w^{-1}\rho, \nu)} = \psi_{\nu,t}(A_\rho) . $$
将$\psi_{\nu,t}$应用于分母恒等式：
$$ \psi_{\rho,t}(A_\nu) = \prod_{\alpha \in \Phi^+} \bigl(e^{t(\nu, \alpha)/2} - e^{-t(\nu, \alpha)/2}\bigr) . $$ {#eq:wchf-specialized}

*商。* 对$A_\rho \cdot \operatorname{ch} L(\lambda) = A_{\lambda + \rho}$应用$\psi_{\rho,t}$，并对$\nu = \rho$和$\nu = \lambda + \rho$使用@eq:wchf-specialized。对$\alpha \in \Phi^+$，有$(\rho, \alpha) > 0$。因此对$t \neq 0$，$\psi_{\rho,t}(A_\rho)$的任何因子都不为$0$，我们可以做除法：
$$ \sum_{\mu} m_\lambda(\mu)\, e^{t(\mu, \rho)} = \prod_{\alpha \in \Phi^+} \frac{e^{t(\lambda + \rho, \alpha)/2} - e^{-t(\lambda + \rho, \alpha)/2}}{e^{t(\rho, \alpha)/2} - e^{-t(\rho, \alpha)/2}} . $$ {#eq:wchf-principal}

*极限。* 左边是$t$的连续函数的有限和。当$t \to 0$时，它趋于$\sum_\mu m_\lambda(\mu) = \dim L(\lambda)$。对实数$a$，商$(e^{ta/2} - e^{-ta/2})/t$趋于$a$。所以右边的每个因子趋于$(\lambda + \rho, \alpha)/(\rho, \alpha)$。把分子和分母同乘以$2/(\alpha, \alpha)$，就得到这个乘积的第二种形式。
:::

方向对证明很重要。方向$\nu$若满足$(\nu, \alpha) = 0$对某个根$\alpha$，则对所有$t$分母$0$。向量$\rho$在基本区域中，它使两边都给出乘积。

## 秩二

设$\alpha = \sum_j a_j\alpha_j$为正根且$\lambda = \sum p_j\omega_j$。令$d_j = \tfrac12(\alpha_j, \alpha_j)$。则$(\omega_j, \alpha_j) = d_j$和$(\omega_i, \alpha_j) = 0$对$i \neq j$成立，所以
$$ (\lambda + \rho, \alpha) = \sum_{j=1}^{\ell} (p_j + 1)a_jd_j . $$ {#eq:wchf-pairing}

::: example ex:wchf-dimension-rank-two (三个公式)
记$A = a + 1$和$B = b + 1$，其中$\lambda = (a, b)$。

- $A_2$：所有$d_j$都相等，根给出$A$、$B$和$A + B$。在$\lambda = 0$处，它们分别是$1$、$1$、$2$。因此$\dim L(a, b) = \tfrac12AB(A + B)$，这就证明了@eq:wchf-sl3-dimension。
- $B_2$：$d_1 = 2$和$d_2 = 1$。根$\alpha_1$、$\alpha_2$、$\alpha_1 + \alpha_2$和$\alpha_1 + 2\alpha_2$给出$2A$、$B$、$2A + B$和$2A + 2B$。所以
$$ \dim L(a, b) = \tfrac16AB(A + B)(2A + B) . $$
- $G_2$：$d_1 = 1$和$d_2 = 3$。根$\alpha_1$、$\alpha_2$、$\alpha_1 + \alpha_2$、$2\alpha_1 + \alpha_2$、$3\alpha_1 + \alpha_2$和$3\alpha_1 + 2\alpha_2$给出
$$ \dim L(a, b) = \tfrac1{120}AB(A + B)(A + 2B)(A + 3B)(2A + 3B) . $$ {#eq:wchf-g2-dimension}

对于$B_2$，这给出$\dim L(1, 0) = 5$、$\dim L(0, 1) = 4$和$\dim L(0, 2) = 10$。它们是$\mathfrak{so}_5$的向量模、自旋模和伴随模。该公式还给出$\dim L(1, 1) = 16$和$\dim L(2, 0) = 14$。对于$G_2$，在$(1, 0)$、$(0, 1)$、$(2, 0)$和$(1, 1)$处分别得到$7$、$14$、$27$和$64$。@fig:wchf-g2-27显示了维数为$27$的模的权重。
:::

::: figure fig:wchf-g2-27 {fig=a9-wchf-g2-27 width=0.8}
模$L(2, 0)$在$G_2$中的$19$个权重及其重数。二倍短根和长根的重数为$1$，短根的重数为$2$，$0$的重数为$3$。维数是$6 + 6 + 6 \cdot 2 + 3 = 27$。
:::

对于$\mathfrak{sl}_n$，令$\lambda + \rho = \sum l_i\varepsilon_i$满足$l_1 > \dots > l_n$。则$\langle\lambda + \rho, \varepsilon_i - \varepsilon_j\rangle = l_i - l_j$且$\langle\rho, \varepsilon_i - \varepsilon_j\rangle = j - i$。所以
$$ \dim L(\lambda) = \prod_{1 \leq i < j \leq n} \frac{l_i - l_j}{j - i} . $$ {#eq:wchf-sl-n-dimension}

## 例外代数

::: algorithm alg:wchf-dimension (韦伊维数公式)
输入整数$\langle\alpha_i, \alpha_j\rangle$和一个主导权重$\lambda = \sum p_j\omega_j$。输出：$\dim L(\lambda)$。

1. 求正根$\alpha = \sum a_j\alpha_j$，并将数$d_j$化为最简形式，消去公因数。
2. 对每一个$\alpha$计算$\sum (p_j + 1)a_jd_j$和$\sum a_jd_j$，并将它们的商相乘。
:::

```go file=examples/A9/characters/characters.go region=dimension
d := big.NewRat(1, 1)
for _, alpha := range s.positive {
    numerator, denominator := 0, 0
    for j, a := range alpha {
        numerator += (lambda[j] + 1) * a * s.lengths[j] // (lambda + rho, alpha)
        denominator += a * s.lengths[j]                 // (rho, alpha)
    }
    d.Mul(d, big.NewRat(int64(numerator), int64(denominator)))
}
return d
```

积是整数，但部分积未必是整数。因此程序使用分数。它给出了五种例外代数的模$L(\omega_i)$的维数，基点编号采用第九章的编号方式，见@fig:wchf-dimensions。

::: figure fig:wchf-dimensions {fig=a9-wchf-dimensions width=0.98}
例外单李代数的模$L(\omega_i)$的维数。每个数字标在Dynkin图的顶点$i$上，小数字是$i$。标记的顶点属于伴随模，其维数分别为$14$、$52$、$78$、$133$和$248$。
:::

最小的非平凡模的维数分别为$7$、$26$、$27$、$56$和$248$，对应$G_2$、$F_4$、$E_6$、$E_7$和$E_8$。前四个分别是$G_2$的$\omega_1$，$F_4$的$\omega_4$，$E_6$的$\omega_1$和$\omega_6$，以及$E_7$的$\omega_7$。对于$E_8$，最小的模是伴随模，其最高权为$\omega_8$。下一个基本模是$L(\omega_1)$，维数为$3875$。这些值是在基本权处取得的，而且已经足够：若$\lambda = \lambda' + \omega_i$，其中$\lambda' \in \Lambda^+$，则$\lambda$的每个因子@eq:wchf-dimension都至少是$\omega_i$的因子。

::: check chk:wchf-dimension
1. 求$L(3, 0)$在$G_2$中的维数。
2. 对于$\mathfrak{sl}_2$，写出定理中的公式和@eq:wchf-principal。
3. $\dim L(k\rho)$如何依赖于整数$k \geq 0$？
:::

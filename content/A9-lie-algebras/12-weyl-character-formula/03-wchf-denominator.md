---
title: Weyl 向量与分母
---

对于$\mathfrak{sl}_2$，分母是$x - x^{-1}$，其中$x = e^{\alpha/2}$，$\alpha$是正根。一般地，我们取所有正根对应的这类因子的乘积。

## Weyl 向量

::: definition def:wchf-weyl-vector (Weyl 向量)
$\Phi$相对于$\Delta$的**Weyl 向量**是正根之和的一半：
$$ \rho = \tfrac12\sum_{\alpha \in \Phi^+} \alpha . $$
:::

::: lean def:wchf-weyl-vector
:::

我们在@eq:hwm-rho中见过它。根之和的一半不一定是权重，所以下面的命题并非自动成立。

::: proposition prop:wchf-rho (用基本权重表示的 Weyl 向量) {lean="none: needs the existence of the fundamental weights, which Mathlib does not give"}
$\rho = \omega_1 + \dots + \omega_\ell$。特别地，$\rho \in \Lambda$，且对每个$i$都有$\langle\rho, \alpha_i\rangle = 1$。
:::

::: proof
设$1 \leq i \leq \ell$。由@lem:wgrp-simple-permutes可知，$s_i$置换除$\alpha_i$外的其余正根，并把$\alpha_i$映为$-\alpha_i$。因此和$2\rho$变化了$-2\alpha_i$，即$s_i\rho = \rho - \alpha_i$。但$s_i\rho = \rho - \langle\rho, \alpha_i\rangle\alpha_i$。所以$\langle\rho, \alpha_i\rangle = 1$。向量$\omega_1 + \dots + \omega_\ell$具有相同的取值，而一个$E$向量由这些取值决定。
:::

所以$\rho$是支配的，且它的所有坐标都是$1$。我们称$\nu \in \Lambda$为严格支配的，如果对所有$i$都有$\langle\nu, \alpha_i\rangle \geq 1$。由命题可知，严格支配的权重就是满足$\lambda \in \Lambda^+$的$\lambda + \rho$中的那些。

::: example ex:wchf-rho-rank-two (秩二)
对于$A_2$，得到$\rho = \alpha_1 + \alpha_2$。对于$B_2$，正根是$\alpha_1$、$\alpha_2$、$\alpha_1 + \alpha_2$和$\alpha_1 + 2\alpha_2$，所以$\rho = \tfrac32\alpha_1 + 2\alpha_2$。这属于$\Lambda$，但不属于$Q$。对于$G_2$，得到$\rho = 5\alpha_1 + 3\alpha_2$（@exr:wchf-rho-g2）。@fig:wchf-rho展示了这三种情形。
:::

::: figure fig:wchf-rho {fig=a9-wchf-rho width=0.98}
$A_2$、$B_2$和$G_2$的正根用细箭头表示，Weyl 向量$\rho$用粗箭头表示。阴影部分就是基本室。在每种情形中，$\rho$都是两个基本权重之和，这两个基本权重是室壁上虚线段的端点。对于$A_2$，$\rho$的箭头会盖住第三个根$\alpha_1 + \alpha_2$。
:::

## 交错和

对$w \in W$，令$\varepsilon(w) = \det w = \pm 1$，即$E$上的行列式。由@def:wgrp-length可知，它是$(-1)^{\ell(w)}$，其中$\ell(w)$是$w$的长度。映射$\varepsilon : W \to \{1, -1\}$是同态，且对每个根$\alpha$都有$\varepsilon(s_\alpha) = -1$。这个符号函数不是对角矩阵上的函数$\varepsilon_i$之一。

称$f \in \mathbb{Z}[\Lambda]$为交错的，如果对所有$w \in W$都有$w(f) = \varepsilon(w)f$。对$\nu \in \Lambda$，规定
$$ A_\nu = \sum_{w \in W} \varepsilon(w)\, e^{w\nu} . $$ {#eq:wchf-alternating}
这是交错的：把$w$替换为$u^{-1}w$，得到$u(A_\nu) = \sum_w \varepsilon(w)e^{uw\nu} = \varepsilon(u)A_\nu$。

::: lemma lem:wchf-alternating (交错元素) {lean="none: needs the action of the Weyl group on the group ring and the sign of its elements; Mathlib has neither"}
$\mathbb{Z}[\Lambda]$中的每个交错$f = \sum_\nu f_\nu e^\nu$都具有形式
$$ f = \sum_{\nu} f_\nu A_\nu , $$
其中求和遍历所有严格支配的$\nu \in \Lambda$。
:::

::: proof
比较$e^{w\nu}$在$w(f) = \varepsilon(w)f$两边的系数。这给出$f_\nu = \varepsilon(w)f_{w\nu}$，所以对所有$w$和$\nu$有$f_{w\nu} = \varepsilon(w)f_\nu$。

假设对某个根$\alpha$有$(\nu, \alpha) = 0$。则$s_\alpha\nu = \nu$，且$f_\nu = -f_\nu$。所以$f_\nu = 0$。其余的$\nu \in \Lambda$都位于室中。由@thm:wgrp-regular可知，$W$置换各个室，且只有$w = 1$把室映到自身。所以每个这样的权重恰好对唯一的$w \in W$以及基本室中唯一的$\nu \in \Lambda$，成为$w\nu$。这些$\nu$对所有$i$都有$\langle\nu, \alpha_i\rangle > 0$，所以它们是严格支配的。于是$f = \sum_\nu\sum_w f_{w\nu}e^{w\nu} = \sum_\nu f_\nu A_\nu$。
:::

## 分母恒等式

::: definition def:wchf-denominator (Weyl 分母)
$\Phi$相对于$\Delta$的**Weyl 分母**是
$$ D = e^\rho\prod_{\alpha \in \Phi^+} (1 - e^{-\alpha}) \in \mathbb{Z}[\Lambda] . $$ {#eq:wchf-denominator}
:::

::: lean def:wchf-denominator
:::

我们可以把它写成更对称的形式。向量$\tfrac12\alpha$不一定属于$\Lambda$：例如对$\mathfrak{sl}_3$，$\langle\tfrac12\alpha_1, \alpha_2\rangle = -\tfrac12$。但它们属于格$\tfrac12\Lambda$。按同样方式定义的环$\mathbb{Z}[\tfrac12\Lambda]$包含$\mathbb{Z}[\Lambda]$，且$W$作用在它上面。在那里，
$$ D = \prod_{\alpha \in \Phi^+} (e^{\alpha/2} - e^{-\alpha/2}) , $$ {#eq:wchf-denominator-half}
因为$e^{\alpha/2}(1 - e^{-\alpha}) = e^{\alpha/2} - e^{-\alpha/2}$，且各$e^{\alpha/2}$的乘积是$e^\rho$。单个因子需要更大的格。乘积则不需要，因为$\rho \in \Lambda$。

::: proposition prop:wchf-denominator (分母恒等式) {lean="none: needs alternating elements and the longest element, which Mathlib does not have"}
$$ \prod_{\alpha \in \Phi^+} (e^{\alpha/2} - e^{-\alpha/2}) = \sum_{w \in W} \varepsilon(w)\, e^{w\rho} . $$ {#eq:wchf-identity}
:::

::: proof
计划是证明$D$是交错的，然后证明其中仅出现一个严格主导权重。

$D$是交错的。将$s_i$应用于@eq:wchf-denominator-half。由@lem:wgrp-simple-permutes可知，它会交换具有$\alpha \neq \alpha_i$的因子。$\alpha_i$的因子变为$e^{-\alpha_i/2} - e^{\alpha_i/2}$，因此其符号发生变化。所以$s_i(D) = -D$。$s_i$生成$W$（@thm:wgrp-generated），所以对所有$w$都有$w(D) = \varepsilon(w)D$。

*只剩一个权重。* 将@eq:wchf-denominator展开。各项为$\pm e^{\rho - \gamma}$，其中$\gamma$是若干不同正根之和。所以$D$中的每个权重都$\leq \rho$。$e^\rho$的系数是$1$，因为只有空和给出$\gamma = 0$。设$\nu$是严格支配的权重，它在$D$中的系数为$\neq 0$。则$\nu = \rho + \tau$，其中$\tau \in \Lambda^+$，而$-\tau = \rho - \nu$是形如$\sum k_i\alpha_i$的和，其中$k_i \geq 0$。所以
$$ (\tau, \tau) = -\sum_i k_i(\tau, \alpha_i) \leq 0 , $$
于是$\tau = 0$。由@lem:wchf-alternating可知，$D = A_\rho$。
:::

这个恒等式说明，该乘积的$2^N$项中，除$\lvert W\rvert$项外其余全部抵消，其中$N$是正根的个数。对于$A_2$、$B_2$和$G_2$，项数分别为$8$、$16$和$64$，其中分别剩下$6$、$8$和$12$项。

::: example ex:wchf-vandermonde ($\mathfrak{sl}_n$的分母)
设 $x_i = e^{\varepsilon_i}$，则 $x_1 \cdots x_n = 1$。正根为 $\varepsilon_i - \varepsilon_j$，其中 $i < j$。因为 $\varepsilon_1 + \dots + \varepsilon_n = 0$，所以 $\rho = \sum_i (n - i)\varepsilon_i$。于是 $e^\rho = \prod_{i<j} x_i$，且
$$ D = \prod_{i < j} x_i(1 - x_jx_i^{-1}) = \prod_{i < j} (x_i - x_j), \qquad A_\rho = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) \prod_{i=1}^{n} x_{\sigma(i)}^{n-i} . $$
和是矩阵 $(x_i^{n-j})$的行列式。因此对于 $\mathfrak{sl}_n$，分母恒等式是范德蒙德行列式的乘积公式。
:::

::: algorithm alg:wchf-alternating (交错和)
输入：整数 $\langle\alpha_i, \alpha_j\rangle$ 和一个严格主导的权重 $\nu$。输出：$A_\nu$的系数。

1. 给$\nu$赋予系数$1$，并将其放入一个列表中。
2. 对列表中的每个 $\mu$ 按顺序，以及对每个 $i$，计算 $s_i\mu$。若它是新权重，就赋予它系数 $\mu$ 的相反数，并把它加入列表。
3. 返回权重及其系数。
:::

该算法列出的 $\nu$ 的轨道与 @alg:hwm-orbit 相同。由 @thm:wgrp-regular，权重 $w\nu$ 互不相同，所以列表共有 $\lvert W\rvert$ 项，且 $w\nu$ 的系数为 $\varepsilon(w)$。

```go file=examples/A9/characters/laurent.go region=alternating
sum := Laurent{p: 1}
for list := []Weight{p}; len(list) > 0; list = list[1:] {
    for i := range c {
        q := weyl.Reflect(c, list[0][:], i)
        if image := (Weight{q[0], q[1]}); sum[image] == 0 {
            sum[image] = -sum[list[0]] // one more reflection
            list = append(list, image)
        }
    }
}
return sum
```

::: check chk:wchf-denominator
1. 计算 $\mathfrak{sl}_4$ 的 $\rho$，用 $\alpha_1, \alpha_2, \alpha_3$ 表示。
2. 在 $A_2$ 中，$A_\nu$ 对 $\nu = \omega_1$ 是什么？
3. 将分母恒等式中的每个 $e^\mu$ 都取为 $1$。两边分别得到什么？
:::

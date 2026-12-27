---
title: 弗罗伊登塔尔公式
---

卡西米尔元作用于$L(\lambda)$时是一个数。我们以两种方式计算其在一个权重空间上的迹。这给出了一条规则，可由较高权重的重数求出每个重数。

## 卡西米尔元的值

设 $c$ 是 Killing 形式 $\kappa$ 关于 $\mathfrak{g}$ 的卡西米尔元。我们选取适合根的基。由 @prop:rtsp-orthogonality，$\kappa$ 将 $L_\alpha$ 与 $L_{-\alpha}$ 配对，且 $H$ 与所有根空间正交。对 $\alpha \in \Phi^+$，选取 $x_\alpha \in L_\alpha$ 和 $y_\alpha \in L_{-\alpha}$，使 $\kappa(x_\alpha, y_\alpha) = 1$。则 $[x_\alpha, y_\alpha] = t_\alpha$，由 @lem:rtsp-root-facts 得，其中 $t_\alpha \in H$ 对所有 $\mu \in H^*$ 满足 $\mu(t_\alpha) = (\mu, \alpha)$。选取 $H$ 的对偶基 $h_1, \dots, h_\ell$ 和 $h'_1, \dots, h'_\ell$。则
$$ c = \sum_{i=1}^{\ell} h_ih'_i + \sum_{\alpha \in \Phi^+} (x_\alpha y_\alpha + y_\alpha x_\alpha) . $$ {#eq:wchf-casimir}

第一个和作用于权为 $\mu$ 的向量时，结果为 $\sum_i \mu(h_i)\mu(h'_i)$。这个数是 $(\mu, \mu)$。因为 $\mu(h) = \kappa(t_\mu, h)$，且 $t_\mu = \sum_i \kappa(t_\mu, h'_i)h_i$，所以 $\kappa(t_\mu, t_\mu) = \sum_i \kappa(t_\mu, h'_i)\kappa(h_i, t_\mu)$。

::: proposition prop:wchf-casimir-value (在最高权模上的值) {lean="none: Mathlib has no Casimir element of a semisimple Lie algebra"}
设 $\lambda \in H^*$。Killing 形式的卡西米尔元 $c$ 在每个最高权为 $\lambda$ 的最高权模上作用为数
$$ \chi_\lambda(c) = (\lambda, \lambda + 2\rho) = (\lambda + \rho, \lambda + \rho) - (\rho, \rho) . $$
:::

::: proof
由@prop:wchf-center-scalar可知，只需考察最高权向量$v$。我们有$x_\alpha v = 0$，所以
$$ (x_\alpha y_\alpha + y_\alpha x_\alpha)v = [x_\alpha, y_\alpha]v = \lambda(t_\alpha)v = (\lambda, \alpha)v . $$
$\alpha \in \Phi^+$的和是$(\lambda, 2\rho)v$。加上$H$的部分，得到$(\lambda, \lambda) + (\lambda, 2\rho)$。该数的另一种形式来源于双线性性质。
:::

对于另一个 Killing 形式的倍数 $t\kappa$，Casimir 元素以及 $H^*$ 上的形式都乘以 $t^{-1}$。因此，当两者属于同一形式时，该公式仍然成立。

::: example ex:wchf-casimir-two-forms (两种形式)
对 $\mathfrak{sl}_2$，形式 $\operatorname{tr}(xy)$ 给出 $(\alpha, \alpha) = 2$。取 $\lambda = \lambda(h)\rho$ 和 $\rho = \tfrac12\alpha$ 时，值为 $\tfrac12\lambda(h)(\lambda(h) + 2)$，如 @eq:wchf-sl2-scalar 所示。Killing 形式给出它的四分之一。

对 $\mathfrak{sl}_3$，形式 $\operatorname{tr}(xy)$ 对所有根给出 $(\alpha, \alpha) = 2$。于是 $(a\omega_1 + b\omega_2, a\omega_1 + b\omega_2) = \tfrac23(a^2 + ab + b^2)$，且在 $L(a, b)$ 上的值为
$$ \tfrac23(a^2 + ab + b^2) + 2(a + b) . $$ {#eq:wchf-casimir-sl3}
在 $L(1, 0)$、$L(1, 1)$ 和 $L(2, 0)$ 上，这分别是 $\tfrac83$、$6$ 和 $\tfrac{20}{3}$。这些是 @ex:ssla-casimir-sl3 和 @ex:ssla-casimir-tensor 中的数。Killing 形式的卡西米尔元取这些值的六分之一。
:::

## 范数递减

::: lemma lem:wchf-norm (最高权重离点$-\rho$最远。) {lean="none: needs the theorem of the highest weight and the Weyl group action on weights; Mathlib has neither"}
设$\lambda \in \Lambda^+$，设$\mu \neq \lambda$为$L(\lambda)$的权重。则$\lvert\mu + \rho\rvert < \lvert\lambda + \rho\rvert$。
:::

::: proof
设$\mu'$是$\mu$轨道中的最高权重。它是$L(\lambda)$的一个权重，因此由@eq:hwm-norm得$(\mu, \mu) = (\mu', \mu') \leq (\lambda, \lambda)$。又$\lambda - \mu = \sum k_i\alpha_i$，其中整数$k_i \geq 0$不全为$0$。由@prop:wchf-rho得$(\rho, \alpha_i) = \tfrac12(\alpha_i, \alpha_i) > 0$。所以$(\lambda, \rho) - (\mu, \rho) > 0$。现在$\lvert\mu + \rho\rvert^2 = (\mu, \mu) + 2(\mu, \rho) + (\rho, \rho)$，命题得证。
:::

## 公式

::: theorem thm:wchf-freudenthal (Freudenthal 公式) {lean="none: needs the Casimir element and the theorem of the highest weight, which Mathlib does not have"}
设$\lambda \in \Lambda^+$和$\mu \in \Lambda$，并写出$m(\mu) = \dim L(\lambda)_\mu$。然后
$$ \bigl(\lvert\lambda + \rho\rvert^2 - \lvert\mu + \rho\rvert^2\bigr)\, m(\mu) = 2\sum_{\alpha \in \Phi^+}\sum_{k \geq 1} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) . $$ {#eq:wchf-freudenthal}
:::

这是**Freudenthal 公式**。这个和是有限的，因为$L(\lambda)$只有有限多个权重。如果$\mu$是一个权重且$\mu \neq \lambda$，那么由@lem:wchf-norm知左边的因子为正。因此，该公式由权重$\mu + k\alpha$的重数决定$m(\mu)$，而这些权重的次数都比$\mu$高。该形式乘以一个正数时，公式不变。

::: proof
计划是计算$c$在$V_\mu$上的迹，其中$V = L(\lambda)$。对每个正根，$x_\alpha y_\alpha$在$V_\mu$上的迹是沿直线$\mu, \mu + \alpha, \mu + 2\alpha, \dots$的和

*单个根。* 设$\alpha \in \Phi^+$。算子$y_\alpha$将$V_\nu$映到$V_{\nu - \alpha}$，而$x_\alpha$把它映回去。设$g_\alpha(\nu)$是$x_\alpha y_\alpha$在$V_\nu$上的迹，若$g_\alpha(\nu) = 0$则令其为$V_\nu = 0$。对有限维空间之间的线性映射$A : X \to Y$和$B : Y \to X$，有$\operatorname{tr}(BA) = \operatorname{tr}(AB)$。取$X = V_\nu$、$Y = V_{\nu + \alpha}$、$A = x_\alpha$和$B = y_\alpha$，可知$y_\alpha x_\alpha$在$V_\nu$上的迹是$g_\alpha(\nu + \alpha)$。差$x_\alpha y_\alpha - y_\alpha x_\alpha = t_\alpha$作用在$V_\nu$上等于数$(\nu, \alpha)$。所以
$$ g_\alpha(\nu) - g_\alpha(\nu + \alpha) = (\nu, \alpha)\, m(\nu) . $$ {#eq:wchf-trace-step}
将这些方程对$\nu = \mu, \mu + \alpha, \mu + 2\alpha, \dots$求和。从某一项起，所有项都是$0$，所以
$$ g_\alpha(\mu) = \sum_{k \geq 0} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) . $$ {#eq:wchf-trace-sum}

*所有根。* 由@prop:wchf-casimir-value，$c$在$V_\mu$上的迹是$(\lambda, \lambda + 2\rho)\,m(\mu)$。由@eq:wchf-casimir，它也等于
$$ (\mu, \mu)\, m(\mu) + \sum_{\alpha \in \Phi^+} \bigl(g_\alpha(\mu) + g_\alpha(\mu + \alpha)\bigr) . $$
由@eq:wchf-trace-step和@eq:wchf-trace-sum可知，括号为$(\mu, \alpha)m(\mu) + 2\sum_{k \geq 1} (\mu + k\alpha, \alpha)m(\mu + k\alpha)$。数字$(\mu, \alpha)$的和是$(\mu, 2\rho)$。所以
$$ \bigl((\lambda, \lambda + 2\rho) - (\mu, \mu + 2\rho)\bigr)m(\mu) = 2\sum_{\alpha \in \Phi^+}\sum_{k \geq 1} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) . $$
左边的因式是 $\lvert\lambda + \rho\rvert^2 - \lvert\mu + \rho\rvert^2$。
:::

该证明不假定$\mu$是权重，也不假定$\mu \neq 0$。对$\mu = 0$，右边的和是$2\sum_\alpha\sum_{k \geq 1} k(\alpha, \alpha)m(k\alpha)$。

::: example ex:wchf-freudenthal-22 ($\mathfrak{sl}_3$的模$L(2, 2)$)
我们取$(\alpha, \alpha) = 2$。于是$\lvert(a, b)\rvert^2 = \tfrac23(a^2 + ab + b^2)$，且$(\nu, \alpha_1)$、$(\nu, \alpha_2)$是$\nu$的坐标。令$\theta = \alpha_1 + \alpha_2 = (1, 1)$。这里$\lambda + \rho = (3, 3)$的范数是$18$，且$m(2, 2) = 1$。只需处理最高权重，因为$W$保持重数。

- $\mu = (3, 0) = \lambda - \alpha_2$. 因子是 $18 - 14 = 4$。三条线上的唯一较高权重是 $\mu + \alpha_2 = (2, 2)$，具有 $((2, 2), \alpha_2) = 2$。因此 $4m = 2 \cdot 2$ 和 $m(3, 0) = 1$。由对称性得 $m(0, 3) = 1$。
- $\mu = (1, 1)$。因子是$18 - 8 = 10$。更高的权重是$\mu + \alpha_1 = (3, 0)$、$\mu + \alpha_2 = (0, 3)$和$\mu + \theta = (2, 2)$。所以$10m = 2(3 + 3 + 4) = 20$，且$m(1, 1) = 2$。
- $\mu = 0$。因子是$18 - 2 = 16$。对这三个正根中的每一个，$\alpha$都在$(1, 1)$的轨道中，而$2\alpha$在$(2, 2)$的轨道中。所以$16m = 2 \cdot 3 \cdot (2 \cdot 2 + 4 \cdot 1) = 48$，且$m(0) = 3$。

@fig:wchf-freudenthal-steps展示了步骤。同样的方法可得@fig:wchf-64。
:::

::: figure fig:wchf-freudenthal-steps {fig=a9-wchf-freudenthal-steps width=0.98}
$L(2, 2)$的重数，按计算顺序排列。第一幅图有$(2, 2)$的轨道。第二幅图加入$(3, 0)$和$(0, 3)$的轨道，第三幅加入$(1, 1)$的轨道，最后一幅加入$0$。新权重用粗圆环标出。这些线表示对一个新最高权重进入求和的权重。
:::

::: figure fig:wchf-64 {fig=a9-wchf-64 width=0.72}
$\mathfrak{sl}_3$的模$L(3, 3)$的$37$个权重及其重数$1, 2, 3, 4$。四层分别有$18$、$12$、$6$和$1$个权重。所以维数是$18 \cdot 1 + 12 \cdot 2 + 6 \cdot 3 + 1 \cdot 4 = 64$。
:::

## 算法

::: algorithm alg:wchf-freudenthal (从最高处往下计算重数)
输入：整数$\langle\alpha_i, \alpha_j\rangle$和一个最高权重$\lambda$。输出：对所有最高权重$\mu \leq \lambda$的$m(\mu)$。

1. 列出主导权重 $\mu \leq \lambda$ 与 @alg:hwm-dominant，使得 $\lambda - \mu$ 的系数之和不减少。放入 $m(\lambda) = 1$。
2. 按顺序对列表中每个$\mu \neq \lambda$和每个$\alpha \in \Phi^+$，在$\nu$是权重时依次取$\nu = \mu + \alpha, \mu + 2\alpha, \dots$。把$m(\nu)$求为$m(\nu')$，取$\nu$轨道中最高权重$\nu'$的重数。把$2(\nu, \alpha)m(\nu)$加到和中。
3. 将和除以$(\lambda + \mu + 2\rho, \lambda - \mu)$得到$m(\mu)$。
:::

除数是@eq:wchf-freudenthal的因子。我们可以在第一个不是权重的$\nu$处停止。因为空间之和$V_{\mu + k\alpha}$是关于$\alpha$的那个$\mathfrak{sl}_2$副本的模，其权重为$\langle\mu, \alpha\rangle + 2k$。由@prop:sltw-symmetric，重数先升到中间再下降，所以权重没有空缺。最高权重$\nu'$在列表中排在$\mu$之前：由@prop:hwm-weight-set，其轨道上所有重量$\leq \nu'$，所以$\mu < \nu \leq \nu'$。

```go file=examples/A9/characters/characters.go region=freudenthal
m := map[string]int{fmt.Sprint(lambda): 1}
for _, x := range dominant[1:] { // from the top down
    sum := 0
    for k, alpha := range s.positive {
        nu := plus(x.mu, s.asWeight[k])
        for m[fmt.Sprint(top(c, nu))] > 0 { // nu is a weight
            sum += 2 * s.form(nu, alpha) * m[fmt.Sprint(top(c, nu))]
            nu = plus(nu, s.asWeight[k])
        }
    }
    factor := 0 // (lambda + mu + 2 rho, lambda - mu)
    for j, g := range x.gamma {
        factor += (lambda[j] + x.mu[j] + 2) * g * s.lengths[j]
    }
    m[fmt.Sprint(x.mu)] = sum / factor
}
return m
```

对于$E_8$，$L(\omega_1)$的主导权重是$\omega_1$、$\omega_8$和$0$。轨道有$2160$、$240$和$1$个元素，程序求得重数$1$、$7$和$35$。所以$\dim L(\omega_1) = 2160 + 7 \cdot 240 + 35 = 3875$。

::: check chk:wchf-freudenthal
1. Killing 形式在单代数的伴随模上取 Casimir 值$1$。最高根$\theta$满足哪个方程？
2. 用@eq:wchf-freudenthal表示$\mathfrak{sl}_2$，可证明$V(m)$的所有权重的重数为$1$。
3. 在@alg:wchf-freudenthal的第2步中，哪些$\nu$发生在$\mathfrak{sl}_3$、$\lambda = (1, 1)$和$\mu = 0$上？
:::

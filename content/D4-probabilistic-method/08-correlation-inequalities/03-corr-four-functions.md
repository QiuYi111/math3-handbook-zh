---
title: 四函数定理
---

哈里斯不等式比较$\mathcal{A} \cap \mathcal{B}$与$\mathcal{A}$和$\mathcal{B}$的乘积。对于非单调的家族，可以用其他家族代替。对$[n]$的子集的两个家族$\mathcal{A}, \mathcal{B}$，令
$$ \mathcal{A} \vee \mathcal{B} = \{ S \cup T : S \in \mathcal{A}, \ T \in \mathcal{B} \} , \qquad \mathcal{A} \wedge \mathcal{B} = \{ S \cap T : S \in \mathcal{A}, \ T \in \mathcal{B} \} , $$
称其为 *交* 的家族和 *并* 的家族。对于函数$\varphi \colon \mathcal{P}([n]) \to [0, \infty)$和家族$\mathcal{A}$，记作$\varphi(\mathcal{A}) = \sum_{S \in \mathcal{A}} \varphi(S)$，与测度的记法相同。

## 定理

下面定理的证明以一个点的情况为基础，此时每个函数有两个取值。

::: lemma lem:corr-four-one (一个点的情况)
设 $\alpha_j, \beta_j, \gamma_j, \delta_j \ge 0$ 对于 $j = 0, 1$，其中
$$ \alpha_0 \beta_0 \le \gamma_0 \delta_0 , \quad \alpha_0 \beta_1 \le \gamma_1 \delta_0 , \quad \alpha_1 \beta_0 \le \gamma_1 \delta_0 , \quad \alpha_1 \beta_1 \le \gamma_1 \delta_1 . $$
然后 $(\alpha_0 + \alpha_1)(\beta_0 + \beta_1) \le (\gamma_0 + \gamma_1)(\delta_0 + \delta_1)$。
:::

::: proof
设 $a = \alpha_0 \beta_0$、$b = \alpha_1 \beta_1$、$c = \alpha_0 \beta_1$ 和 $d = \alpha_1 \beta_0$，使得 $ab = cd$，且左边为 $a + b + c + d$。设 $x = \gamma_1 \delta_0$。若 $x = 0$，则 $c = d = 0$，且左边为 $a + b \le \gamma_0 \delta_0 + \gamma_1 \delta_1$，它不超过右边。

设 $x > 0$。则 $\gamma_1 > 0$ 和 $\delta_0 > 0$，且 $\gamma_0 \delta_1 = (\gamma_0 \delta_0)(\gamma_1 \delta_1)/x \ge ab/x$。所以右边是
$$ \gamma_0 \delta_0 + \gamma_1 \delta_1 + \gamma_1 \delta_0 + \gamma_0 \delta_1 \ge a + b + x + \frac{ab}{x} = a + b + x + \frac{cd}{x} . $$
由于$c \le x$和$d \le x$，我们有$x + cd/x - c - d = (x - c)(x - d)/x \ge 0$。因此右边至少为$a + b + c + d$。
:::

::: lean lem:corr-four-one
:::

**四函数定理**由Ahlswede和Daykin提出，也称为Ahlswede-Daykin不等式，它将每一对集合上的不等式转化为每一对族上的不等式。

::: theorem thm:corr-four-functions (四函数定理)
设$n \ge 0$，且设$\alpha, \beta, \gamma, \delta \colon \mathcal{P}([n]) \to [0, \infty)$满足
$$ \alpha(S) \, \beta(T) \le \gamma(S \cup T) \, \delta(S \cap T) \qquad \text{for all } S, T \subseteq [n] . $$ {#eq:corr-four-hyp}
则对所有由$[n]$的子集构成的家族$\mathcal{A}, \mathcal{B}$，
$$ \alpha(\mathcal{A}) \, \beta(\mathcal{B}) \le \gamma(\mathcal{A} \vee \mathcal{B}) \, \delta(\mathcal{A} \wedge \mathcal{B}) . $$ {#eq:corr-four}
:::

::: proof
计划：化为$\mathcal{A} = \mathcal{B} = \mathcal{P}([n])$，然后对$n$进行归纳，使用@lem:corr-four-one。

先做化简。设 $\alpha' = \alpha \, \mathbf{1}_{\mathcal{A}}$、$\beta' = \beta \, \mathbf{1}_{\mathcal{B}}$、$\gamma' = \gamma \, \mathbf{1}_{\mathcal{A} \vee \mathcal{B}}$ 和 $\delta' = \delta \, \mathbf{1}_{\mathcal{A} \wedge \mathcal{B}}$。它们满足@eq:corr-four-hyp。若 $S \notin \mathcal{A}$ 或 $T \notin \mathcal{B}$ 成立，则左边为 $0$。否则 $S \cup T \in \mathcal{A} \vee \mathcal{B}$ 和 $S \cap T \in \mathcal{A} \wedge \mathcal{B}$，所以两边取值不变。于是@eq:corr-four对$\alpha, \beta, \gamma, \delta, \mathcal{A}, \mathcal{B}$成立，等价于$\mathcal{A} = \mathcal{B} = \mathcal{P}([n])$对$\alpha', \beta', \gamma', \delta'$成立。

因此我们通过对$n$进行归纳来证明$\alpha(\mathcal{P}([n])) \, \beta(\mathcal{P}([n])) \le \gamma(\mathcal{P}([n])) \, \delta(\mathcal{P}([n]))$。当$n = 0$时，这就是@eq:corr-four-hyp在$S = T = \emptyset$时的情形。设$n \ge 1$。对每个$\varphi \in \{\alpha, \beta, \gamma, \delta\}$和$S \subseteq [n - 1]$，令$\varphi^*(S) = \varphi(S) + \varphi(S \cup \{n\})$。则$\varphi^*(\mathcal{P}([n - 1])) = \varphi(\mathcal{P}([n]))$，由归纳假设，只需证明@eq:corr-four-hyp对$\alpha^*, \beta^*, \gamma^*, \delta^*$在$\mathcal{P}([n - 1])$上成立。

固定$S, T \subseteq [n - 1]$，将$S + n$记作$S \cup \{n\}$。对@lem:corr-four-one取$\alpha_0, \alpha_1$=$\alpha$在$S$和$S + n$处的值，取$\beta_0, \beta_1$=$\beta$在$T$和$T + n$处的值。取$\gamma_0, \gamma_1$=$\gamma$在$S \cup T$和$S \cup T + n$处的值，取$\delta_0, \delta_1$=$\delta$在$S \cap T$和$S \cap T + n$处的值。它的四个假设是@eq:corr-four-hyp，分别针对配对$(S, T)$、$(S, T + n)$、$(S + n, T)$ 和$(S + n, T + n)$。例如$S \cup (T + n) = S \cup T + n$和$S \cap (T + n) = S \cap T$，因为$n \notin S$。由引理得$\alpha^*(S) \, \beta^*(T) \le \gamma^*(S \cup T) \, \delta^*(S \cap T)$。
:::

::: lean thm:corr-four-functions
:::

@fig:corr-four-functions手工验证了假设。这里$\alpha(S) \beta(T) = f(S) g(T) \le f(S \cup T) \, g(S \cup T)$，因为$f$和$g$是递增的。除以$16$后，在均匀测度下，结论为$\mathbb{E}[f] \, \mathbb{E}[g] = 4 \le 4.5 = \mathbb{E}[fg]$。@sec:corr-fkg把这个例子变成了一个证明。

::: figure fig:corr-four-functions {fig=d4-corr-four-functions width=1}
$\mathcal{P}([2])$上的四个函数$\alpha = f$、$\beta = g$、$\gamma = fg$ 和 $\delta = 1$，其中$f = (1, 2, 2, 3)$和$g = (1, 1, 3, 3)$是$\emptyset, \{1\}, \{2\}, [2]$上的递增函数。 (a) 每个集合处的值$(\alpha, \beta, \gamma, \delta)$。 (b) 在$16$个配对$(S, T)$中的每一对处，假设@eq:corr-four-hyp成立，其中$6$个等式用强调色标出。对$\mathcal{A} = \mathcal{B} = \mathcal{P}([2])$的结论是$8 \cdot 8 = 64 \le 72 = 18 \cdot 4$。
:::

## 对数超模函数

$\alpha = \beta = \gamma = \delta$的情形有一个名称。

::: definition def:corr-log-supermodular (对数超模函数)
设 $n \ge 0$。函数$\varphi \colon \mathcal{P}([n]) \to [0, \infty)$是**对数超模函数**，当且仅当
$$ \varphi(S) \, \varphi(T) \le \varphi(S \cup T) \, \varphi(S \cap T) \qquad \text{for all } S, T \subseteq [n] . $$ {#eq:corr-lsm}
若$\mathcal{P}([n])$上的测度作为函数是对数超模函数，就称它为对数超模测度。
:::

::: lean def:corr-log-supermodular
:::

当$\varphi > 0$时，条件说明$\log \varphi(S \cup T) + \log \varphi(S \cap T) \ge \log \varphi(S) + \log \varphi(T)$，所以$\log \varphi$是*超模的*。若$S \subseteq T$，则@eq:corr-lsm取等号，因此该条件只对不可比的集合给出实质信息。

每个乘积测度都是对数超模的，此时@eq:corr-lsm取等号。对$i$而言，@eq:corr-lsm的两边是$\varphi = \mu_p$的同一个因子。$p_i^2$（当$i \in S \cap T$时），$p_i (1 - p_i)$（当$i$恰为$S, T$中的一个时），以及$(1 - p_i)^2$（当$i$不在这两个集合中时）。对正的测度，反过来也成立（@exr:corr-product-lsm）。满足$\varphi(\{1\}) \, \varphi(\{2\}) > \varphi([2]) \, \varphi(\emptyset)$的函数不是对数超模的，例如大小为$1$的集合所成的族的示性函数。

若$\varphi$是对数超模的，则@thm:corr-four-functions，取四个$\varphi$的副本得到$\varphi(\mathcal{A}) \, \varphi(\mathcal{B}) \le \varphi(\mathcal{A} \vee \mathcal{B}) \, \varphi(\mathcal{A} \wedge \mathcal{B})$对所有家族成立。取$\varphi = 1$时，这就成为关于家族大小的命题。

::: corollary cor:corr-daykin (Daykin不等式)
设 $n \ge 0$。对$[n]$的子集构成的所有家族$\mathcal{A}, \mathcal{B}$，
$$ |\mathcal{A}| \, |\mathcal{B}| \le |\mathcal{A} \vee \mathcal{B}| \, |\mathcal{A} \wedge \mathcal{B}| . $$ {#eq:corr-daykin}
:::

::: proof
函数$\varphi = 1$满足@eq:corr-four-hyp，其中取$\alpha = \beta = \gamma = \delta = \varphi$，且$\varphi(\mathcal{A}) = |\mathcal{A}|$。应用@thm:corr-four-functions。
:::

::: lean cor:corr-daykin
:::

@fig:corr-daykin给出了一个例子。@exr:corr-daykin-downsets表明，对两个下集，@cor:corr-daykin再次给出克莱特曼形式@eq:corr-kleitman。

::: figure fig:corr-daykin {fig=d4-corr-daykin width=1}
(a) 立方体$\mathcal{P}([3])$上的家族$\mathcal{A} = \{1, 12, 13\}$和$\mathcal{B} = \{2, 12, 23\}$。 (b) 并$\mathcal{A} \vee \mathcal{B} = \{12, 123\}$和交$\mathcal{A} \wedge \mathcal{B} = \{\emptyset, 1, 2, 3, 12\}$。于是$|\mathcal{A}| \, |\mathcal{B}| = 9 \le 2 \cdot 5$。
:::

## 用程序检验定理

该程序在所有$4^n$组集合对上检验假设，然后比较@eq:corr-four的两边。用相对容差吸收乘积的舍入误差。

::: algorithm alg:corr-check-four (检查四个函数定理)
1. 对$[n]$的每一对子集$(S, T)$，比较$\alpha(S) \beta(T)$与$\gamma(S \cup T) \delta(S \cap T)$，若左边更大则记录一次失败
2. 构成家族$\mathcal{A} \vee \mathcal{B}$和$\mathcal{A} \wedge \mathcal{B}$
3. 返回假设是否成立，以及@eq:corr-four两边的值
:::

```go file=examples/D4/correlation/correlation.go region=check-four
hyp = true
for s := range alpha {
    for t := range beta {
        if alpha[s]*beta[t] > gamma[s|t]*delta[s&t]*(1+tol) {
            hyp = false // a pair (S, T) breaks the hypothesis
        }
    }
}
lhs = sumOn(alpha, a) * sumOn(beta, b)
rhs = sumOn(gamma, Join(a, b)) * sumOn(delta, Meet(a, b))
return hyp, lhs, rhs
```

测验随机抽取$\alpha$、$\beta$和$\delta$，对每个$\gamma(C)$取至少为最大的$\alpha(S) \beta(T)/\delta(S \cap T)$乘以$S \cup T = C$的值。该结论在这$1000$类带有随机族的案例中成立。数据$\alpha = (1, 2)$和$\beta = \gamma = \delta = (1, 1)$在$\mathcal{P}([1])$上不满足假设，程序检测到了这一点。

::: check chk:corr-four-functions
1. 当$\mathcal{A} = \{\emptyset\}$时，对任意一族$\mathcal{B}$，求$\mathcal{A} \vee \mathcal{B}$和$\mathcal{A} \wedge \mathcal{B}$。此时@eq:corr-daykin说明了什么？
2. @lem:corr-four-one的四个假设中，哪一个对$\alpha_0 = \alpha_1 = \beta_0 = \beta_1 = 1$、$\gamma = (1, 1)$和$\delta = (2, 0)$不成立？结论是否仍然成立？
3. 函数$\varphi(S) = 2^{|S|^2}$在$\mathcal{P}([n])$上是对数超模函数吗？
:::

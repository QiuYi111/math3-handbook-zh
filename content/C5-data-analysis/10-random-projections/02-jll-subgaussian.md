---
title: 亚高斯变量
---

$Gx$的每个元素都是独立项的和$\sum_j g_j x_j$。对于符号矩阵，这个和不是正态的，但其尾部衰减得和正态尾部一样快。

## 定义

::: definition def:jll-subgaussian (亚高斯随机变量)
设 $\sigma \ge 0$。随机变量 $X$ 是 **亚高斯** 的，其 **方差代理** 为 $\sigma^2$，当且仅当 $\operatorname{E} X = 0$ 且
$$ \operatorname{E} e^{tX} \le e^{\sigma^2 t^2 / 2} \quad \text{for every } t \in \mathbb{R} . $$ {#eq:jll-subgaussian}
我们写$X \in \operatorname{subG}(\sigma^2)$。
:::

::: lean def:jll-subgaussian
:::

@eq:jll-subgaussian的右边是均值为 0、方差为$\sigma^2$的正态变量的矩生成函数（@prop:mgf-normal）。由此立即得到三个事实。若$X \in \operatorname{subG}(\sigma^2)$，则对每个实数$c$有$cX \in \operatorname{subG}(c^2 \sigma^2)$，且对每个$\tau \ge \sigma$有$X \in \operatorname{subG}(\tau^2)$。$X$的方差至多为$\sigma^2$（@exr:jll-variance-proxy）。

::: proposition prop:jll-gaussian-bounded (正态变量与有界变量)
1. 如果$X$服从均值为0、方差为$\sigma^2$的正态分布，则$X \in \operatorname{subG}(\sigma^2)$。
2. 若$a \le X \le b$且$\operatorname{E} X = 0$，则$X \in \operatorname{subG}\big((b - a)^2/4\big)$。

特别地，一个随机符号和一个在$[-1, 1]$上均匀分布的变量属于$\operatorname{subG}(1)$。
:::

::: proof
对于第 1 部分，@prop:mgf-normal给出$\operatorname{E} e^{tX} = e^{\sigma^2 t^2/2}$，所以@eq:jll-subgaussian取等号成立。对于第 2 部分，Hoeffding 引理（@lem:lln-hoeffding-lemma）给出
$$ \operatorname{E} e^{tX} \le e^{t^2 (b - a)^2 / 8} = e^{\sigma^2 t^2 / 2} \quad \text{with } \sigma^2 = \frac{(b - a)^2}{4} . $$
随机符号和均匀变量都有均值 0，并且都落在$[-1, 1]$中，所以$\sigma^2 = 2^2/4 = 1$。
:::

::: lean prop:jll-gaussian-bounded
:::

第 2 部分给出的方差代理并不总是最小的：在$[-1, 1]$上均匀分布的变量属于$\operatorname{subG}(\frac13)$（@exr:jll-uniform-proxy）。

## 尾部界限

::: proposition prop:jll-subgaussian-tail (亚高斯尾)
设$X \in \operatorname{subG}(\sigma^2)$，其中$\sigma > 0$。对任意$s \ge 0$，
$$ P(X \ge s) \le e^{-s^2/(2\sigma^2)} , \qquad P(\lvert X \rvert \ge s) \le 2 e^{-s^2/(2\sigma^2)} . $$ {#eq:jll-subgaussian-tail}
:::

::: proof
由 Chernoff 界（@thm:chernoff-bound）和@eq:jll-subgaussian，对任意$t \ge 0$，
$$ P(X \ge s) \le e^{-ts} \operatorname{E} e^{tX} \le \exp\Big( -ts + \frac{\sigma^2 t^2}{2} \Big) . $$
指数在$t = s/\sigma^2$处最小，此时等于$-s^2/(2\sigma^2)$。这是第一个界。变量$-X$的均值为 0，且满足$\operatorname{E} e^{t(-X)} = \operatorname{E} e^{(-t)X} \le e^{\sigma^2 t^2/2}$，所以$-X \in \operatorname{subG}(\sigma^2)$和$P(X \le -s) \le e^{-s^2/(2\sigma^2)}$。并集界（@thm:union-bound）把两个尾部相加。
:::

::: lean prop:jll-subgaussian-tail
:::

@fig:jll-subgaussian将该界与三个精确的尾部进行比较。

::: figure fig:jll-subgaussian {fig=c5-jll-subgaussian width=1}
$\operatorname{subG}(1)$中三个变量的双侧尾部$P(\lvert X \rvert \ge s)$随$s$的变化，纵轴为对数刻度：一个标准正态变量、一个随机符号，以及一个在$[-1, 1]$上均匀分布的变量。虚线曲线为@prop:jll-subgaussian-tail的界$2 e^{-s^2/2}$。符号变量和均匀变量在$s = 1$之外不再有尾部概率。
:::

对于标准正态变量$Z$，$P(\lvert Z \rvert \ge 3) = 0.0027$与界$2 e^{-4.5} = 0.0222$相比。该界偏大，但其指数是正确的。

## 独立变量的和

::: theorem thm:jll-subgaussian-sum (亚高斯变量的和)
设$X_1, \dots, X_n$为相互独立的随机变量，其分布为$X_i \in \operatorname{subG}(\sigma_i^2)$，设$a_1, \dots, a_n$为实数。则
$$ \sum_{i=1}^n a_i X_i \in \operatorname{subG}\Big( \sum_{i=1}^n a_i^2 \sigma_i^2 \Big) . $$ {#eq:jll-subgaussian-sum}
:::

::: proof
由期望的线性性质（@thm:linearity-expectation），该和的均值为 0。对每个$t$，变量$e^{t a_i X_i}$相互独立，所以它们乘积的期望等于各自期望的乘积（@thm:expectation-product-independent）。取@eq:jll-subgaussian，在点$t a_i$处，
$$ \operatorname{E} \exp\Big( t \sum_{i=1}^n a_i X_i \Big) = \prod_{i=1}^n \operatorname{E} e^{(t a_i) X_i} \le \prod_{i=1}^n e^{\sigma_i^2 a_i^2 t^2 / 2} = \exp\Big( \frac{t^2}{2} \sum_{i=1}^n a_i^2 \sigma_i^2 \Big) . $$
:::

::: lean thm:jll-subgaussian-sum
:::

证明需要独立性。没有它，$X + X = 2X$在$\operatorname{subG}(4\sigma^2)$中，一般不在$\operatorname{subG}(2\sigma^2)$中（@exr:jll-independence）。

该定理用两行给出P1的霍夫丁不等式（@thm:hoeffding）。设$X_1, \dots, X_n$相互独立，且$a_i \le X_i \le b_i$，并设$S = \sum_i X_i$。由@prop:jll-gaussian-bounded，$X_i - \operatorname{E} X_i \in \operatorname{subG}((b_i - a_i)^2/4)$。由@thm:jll-subgaussian-sum和@prop:jll-subgaussian-tail，
$$ P(S - \operatorname{E} S \ge s) \le \exp\Big( -\frac{2 s^2}{\sum_i (b_i - a_i)^2} \Big) . $$ {#eq:jll-hoeffding}

## 投影的一行

设$g \in \mathbb{R}^d$的各个元素相互独立，服从$\operatorname{subG}(1)$中的正态分布或符号分布，且$x \in \mathbb{R}^d$固定。由@thm:jll-subgaussian-sum，有$g^{\mathsf T} x \in \operatorname{subG}(\lVert x \rVert^2)$；再由@prop:jll-subgaussian-tail，
$$ P\big( \lvert g^{\mathsf T} x \rvert \ge s \lVert x \rVert \big) \le 2 e^{-s^2/2} . $$
所以$Gx$的每个元素都具有尺度为$\lVert x \rVert$的正态尾部。下一节给出$\lVert Gx \rVert^2$的尾部上界，它是$k$个此类元素的平方之和，且各平方相互独立。

::: check chk:jll-subgaussian
1. 设$X$以概率$\frac12$分别取$1$和$-1$。证明$\operatorname{E} e^{tX} = \cosh t$。@prop:jll-gaussian-bounded给出哪个代理？它对$3X$给出哪个代理？
2. 设$X \in \operatorname{subG}(\sigma^2)$。$X + X$属于$\operatorname{subG}(2\sigma^2)$吗？@thm:jll-subgaussian-sum的哪条假设不成立？
3. 抛掷一枚公平硬币100次，@eq:jll-hoeffding对$P(\lvert S - 50 \rvert \ge 20)$给出什么结果？
:::

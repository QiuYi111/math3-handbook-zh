---
title: 李雅普诺夫指数
---

在@fig:chao-sensitive中，$L$的两个相近轨道的距离按$2^n$增长。$x$处一个大小为$h$的小误差，经过$n$步后约为$(f^n)'(x) \, h$，由链式法则得@eq:orb-cycle-derivative
$$ \frac1n \log \bigl| (f^n)'(x) \bigr| = \frac1n \sum_{k=0}^{n-1} \log |f'(x_k)| , \qquad x_k = f^k(x) . $$ {#eq:chao-mean-log}
这是沿轨道拉伸的平均速率。

::: definition def:chao-lyapunov-exponent (李雅普诺夫指数)
设$f$是区间上的一个$C^1$映射，设$x$是满足$f'(x_k) \ne 0$对所有$k \ge 0$的点。$x$的**李雅普诺夫指数**是
$$ \lambda(x) = \lim_{n \to \infty} \frac1n \log \bigl| (f^n)'(x) \bigr| $$
当极限存在时，上指数$\bar\lambda(x)$是上极限，它在$[-\infty, \infty)$中始终存在。
:::

周期为$p$的周期轨道满足$\lambda(x) = \frac1p \log |(f^p)'(x)|$，因为和@eq:chao-mean-log每$p$项重复一次。所以循环吸引时指数为负，排斥时为正。典型点上的正指数是混沌的通常数值标志。

::: proposition prop:chao-tent-exponent (帐篷映射与逻辑斯蒂映射的指数)
1. 如果$x$在帐篷映射$T$下的轨道不经过$\frac12$，那么$\lambda(x) = \log 2$。
2. 设$x \in (0, 1)$，令$x_n = L^n(x)$，其中$L(x) = 4x(1-x)$。如果没有$x_n$等于$0$，则
$$ \bigl| (L^n)'(x) \bigr| = 2^n \, \frac{\sqrt{x_n (1 - x_n)}}{\sqrt{x (1 - x)}} , $$ {#eq:chao-logistic-derivative}
并且$\bar\lambda(x) = \log 2$。如果$x$的轨道是周期的，那么$\lambda(x) = \log 2$。
:::

::: proof
1. 只要$y \ne \frac12$，就有$T'(y) = \pm 2$，所以@eq:chao-mean-log的每一项都是$\log 2$。

2. 设$h(y) = \sin^2(\pi y/2)$，则由@prop:orb-tent-logistic得$L \circ h = h \circ T$，于是$L^n \circ h = h \circ T^n$。设$x = h(y)$。求导得$(L^n)'(x) \, h'(y) = h'(T^n y) \, (T^n)'(y)$，其中$|(T^n)'(y)| = 2^n$由第一部分给出。这里$h'(y) = \pi \sin(\pi y/2) \cos(\pi y/2) = \pi \sqrt{x(1 - x)}$，同理$h'(T^n y) = \pi \sqrt{x_n(1 - x_n)}$。由此得@eq:chao-logistic-derivative。若$x_n = \frac12$或$x_n = 1$，则轨道的后面某点等于$0$。所以轨道避开这些点，公式对每个$n$都成立。现在
$$ \frac1n \log \bigl| (L^n)'(x) \bigr| = \log 2 + \frac{1}{2n} \log \bigl( x_n (1 - x_n) \bigr) - \frac{1}{2n} \log \bigl( x (1 - x) \bigr) , $$
并且 $x_n(1 - x_n) \le \frac14$，所以 $\bar\lambda(x) \le \log 2$。轨道不可能永远靠近 $0$ 和 $1$。从靠近 $1$ 的地方，它会到达靠近 $0$ 的地方；在靠近 $0$ 时，每一步至少乘以 $3$，因为当 $y \le \frac14$ 时，$L(y) \ge 3y$。所以对无穷多个 $n$，$x_n(1 - x_n) \ge \eta > 0$，并且 $\bar\lambda(x) = \log 2$。在周期轨道上，$x_n(1 - x_n)$ 只取有限多个正值，所以极限存在。
:::

@fig:chao-lyapunov-logistic显示了逻辑斯蒂族沿其分岔图的指数。在级联上和窗口内，指数为负，那里的吸引子是周期轨道。在每次翻转处，指数触及 $0$，那里的周期轨道的乘数经过 $-1$。在 $\mu_\infty$ 之后，大多数参数给出正指数，而 $\mu = 4$ 给出 $\log 2$。

::: figure fig:chao-lyapunov-logistic {fig=n10-chao-lyapunov-logistic panels=1 width=1.0}
上方：$f_\mu$ 关于 $2.8 \le \mu \le 4$ 的分岔图。下方：Lyapunov 指数 $\lambda(\mu)$，即在 $0.3$ 的轨道经过 $2000$ 步后，$4000$ 步的平均值 $\log |f_\mu'(x_k)|$，于 $600$ 参数下截断至 $-2$。在 $\mu_1 = 3$ 和 $\mu_2 = 3.449$ 的翻转处为 $0$，白色窗口内为负，大部分混沌区间为正。
:::

在 $\mathbb{R}^d$ 中，由链式法则，$F^n$ 在 $x$ 处的导数是矩阵的乘积：
$$ DF^n(x) = DF(x_{n-1}) \cdots DF(x_1) \, DF(x_0) . $$ {#eq:chao-product}
向量 $v$ 以速率 $\lambda(x, v) = \lim \frac1n \log |DF^n(x) v|$ 增长。不同方向可以有不同的速率。Oseledets 定理 [@oseledets1968] 指出，对于不变测度的几乎每一个点，这些极限都存在，并且最多取 $d$ 个值 $\lambda_1 \ge \cdots \ge \lambda_d$，即李雅普诺夫指数。和 $\lambda_1 + \cdots + \lambda_j$ 是 $j$ 维体积增长的速率。特别地，$\lambda_1 + \cdots + \lambda_d$ 是轨道上 $\log |\det DF|$ 的平均值。

乘积 @eq:chao-product 无法直接计算：每一列都转向最快的方向，元素会溢出。QR 分解让各个方向分开。从 $Q_0 = I$ 开始，每一步把 $DF(x_k) Q_k = Q_{k+1} R_{k+1}$ 分解，其中 $Q_{k+1}$ 正交，$R_{k+1}$ 是主对角线为正的上三角矩阵。于是 $DF^n(x) = Q_n R_n \cdots R_1$。上三角矩阵乘积的主对角线，是各矩阵主对角线元素的乘积。它的前 $j$ 列张成前 $j$ 个坐标方向的像；这个像的 $j$ 维体积，等于前 $j$ 个对角线元素的乘积。所以
$$ \lambda_j \approx \frac1n \sum_{k=1}^{n} \log (R_k)_{jj} . $$ {#eq:chao-qr}

::: algorithm alg:chao-lyapunov (用 QR 步骤计算李雅普诺夫指数)
1. 输入：映射 $F$，定义域 $\mathbb{R}^d$，其雅可比矩阵 $DF$，起点 $x$，暂态步数 $T$，步数 $n$
2. 重复 $T$ 次：$x \leftarrow F(x)$
3. $Q \leftarrow I$; $S_1, \ldots, S_d \leftarrow 0$
4. 重复 $n$ 次：$M \leftarrow DF(x) \, Q$；通过 Gram-Schmidt 方法对 $M$ 的列进行正交化，保留第 $j$ 列在去掉前面列后的长度 $r_j$；$Q \leftarrow$ 为结果；$S_j \leftarrow S_j + \log r_j$；$x \leftarrow F(x)$
5. 返回 $S_1/n, \ldots, S_d/n$
:::

`chaos`包中的函数`Lyapunov`遵循该算法。

```go file=examples/N10/chaos/chaos.go region=lyapunov
d := len(x)
for k := 0; k < transient; k++ {
    x = f(x)
}
q := make([][]float64, d) // the columns of Q, start from the identity
for j := range q {
    q[j] = make([]float64, d)
    q[j][j] = 1
}
sum := make([]float64, d)
for k := 0; k < n; k++ {
    J := jac(x)
    for j := range q { // replace each column v by J v
        v := make([]float64, d)
        for i := range v {
            v[i] = dot(J[i], q[j])
        }
        q[j] = v
    }
    for j, r := range qr(q) {
        sum[j] += math.Log(r)
    }
    x = f(x)
}
for j := range sum {
    sum[j] /= float64(n)
}
return sum
```

这些测试在三个映射上进行检验。猫映射处处具有$DF = A$，其指数为$\pm \log \frac{3 + \sqrt5}{2} = \pm 0.96242$。逻辑斯蒂映射在$\mu = 4$处给出$0.6931 = \log 2$。亨诺映射以$H(x, y) = (1 - a x^2 + y, \, b x)$和$a = 1.4$及$b = 0.3$的形式呈现，其研究对象为@sec:chao-attractors，具有$\det DH = -b$，因此$\lambda_1 + \lambda_2 = \log 0.3$。计算得到的指数为$0.4195$和$-1.6235$。

对于流，$DF$ 换成流的导数，它沿解的变分方程（N4）求解。`LyapunovFlow` 用龙格-库塔法把系统和它的变分方程一起积分，每 $\tau$ 步做一次 QR 步骤。取 $h = 0.005$，时间 $4000$，对洛伦兹系统，它给出
$$ \lambda_1 = 0.908 , \qquad \lambda_2 = -0.0001 , \qquad \lambda_3 = -14.5745 . $$
更短的运行或更大的步长会使 $\lambda_1$ 在 $0.90$ 和 $0.91$ 之间变化，所以只有第一位小数是确定的。中间的指数对应流的方向：沿这个方向，同一条解上的两个点既不靠近也不分开，所以它是 $0$。三个指数之和为 $-13.6667$，即向量场的散度 $-(\sigma + 1 + \beta) = -\frac{41}{3}$，符合刘维尔公式。按第一个指数，误差 $10^{-8}$ 经过约 $\log(10^8)/0.908 = 20$ 个时间单位后应达到 $1$。在 @fig:chao-opening 中却需要 $32$：指数是长期平均，解的一小段上的拉伸可能与该指数相差很远。

::: check chk:chao-lyapunov
1. 求 $f_\mu$ 的不动点 $p_\mu = 1 - 1/\mu$ 的指数，以及它等于 $0$ 时的参数。
2. 线性映射 $x \mapsto Mx$ 在 $M = \operatorname{diag}(3, \frac12)$ 时，李雅普诺夫指数是多少？
3. 为什么 @alg:chao-lyapunov 要先运行一段暂态？
:::

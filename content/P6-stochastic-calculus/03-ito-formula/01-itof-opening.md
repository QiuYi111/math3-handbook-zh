---
title: 「链式法则失效」
---

设路径$a$属于$C^1$，$f$属于$C^1$，普通微积分的链式法则给出$f(a(t)) = f(a(0)) + \int_0^t f'(a(s)) \, a'(s) \, ds$。对有限变差的连续路径也一样，用斯蒂尔杰斯积分写成$\int f'(a) \, da$。事实上，对任一划分$0 = t_0 < t_1 < \dots < t_n = t$，由中值定理和$a$的连续性，可得$s_k$在$[t_k, t_{k+1}]$中，使$f(a(t_{k+1})) - f(a(t_k)) = f'(a(s_k)) \, (a(t_{k+1}) - a(t_k))$。对每个划分，这些项之和为$f(a(t)) - f(a(0))$；当细度趋于$0$时，它趋于斯蒂尔杰斯积分，该积分由@thm:bv-rs-exists存在，因为$f'(a)$连续。把它用于布朗路径，取$f(x) = x^2$，会得到$B_t^2 = 2 \int_0^t B_s \, dB_s$。而第2.5节得到的是
$$ B_t^2 = 2 \int_0^t B_s \, dB_s + t , $$
这就是@eq:itoi-bdb。额外项$t$是$B$的二次变差。

泰勒公式表明，对任意$f$属于$C^2$，这一项从哪里来。取划分$0 = t_0 < \dots < t_n = t$，记$\Delta_k B = B_{t_{k+1}} - B_{t_k}$，$\Delta_k t = t_{k+1} - t_k$。则
$$ f(B_t) - f(B_0) = \sum_k f'(B_{t_k}) \, \Delta_k B + \frac12 \sum_k f''(\xi_k) \, (\Delta_k B)^2 , $$
其中$\xi_k$在$B_{t_k}$和$B_{t_{k+1}}$之间。当网格趋于$0$时，第一个和由@prop:itoi-riemann趋于$\int_0^t f'(B) \, dB$。对有限变差路径，第二个和趋于$0$。对$B$则不是这样：$(\Delta_k B)^2$的均值为$\Delta_k t$，平方和趋于$t$，第二个和的表现像$\frac12 \sum_k f''(B_{t_k}) \, \Delta_k t$，它趋于$\frac12 \int_0^t f''(B_s) \, ds$。结果应为
$$ f(B_t) = f(B_0) + \int_0^t f'(B_s) \, dB_s + \frac12 \int_0^t f''(B_s) \, ds . $$ {#eq:itof-one}
经验法则为：$(dB)^2 = dt$；在$df(B)$的二阶展开中，$dB$的平方与$dt$数量相当且保留。第3.3节以一般形式证明了@eq:itof-one，而@exr:itof-taylor则将泰勒论证本身转化为证明。

::: example ex:itof-exp (布朗路径的指数函数)
取$f(x) = e^x$，于是$f' = f'' = f$；在$[0, 1]$上取@ex:itoi-three-sums的路径，共$2000$步，终点为$B_1 = -0.0520$。变化量为$e^{B_1} - 1 = -0.0507$。$e^{B} \, dB$的左端和为$-0.7394$，所以链式法则漏掉了约$0.689$的变化。$e^{B} \, dt$的左端和的一半为$0.7033$，而@eq:itof-one的两个和相加得$-0.0361$。剩余误差约$-0.015$，来自网格；在同一条路径上每隔十个点取一点，共$200$步，误差约为$-0.077$。@fig:itof-taylor按时间依次跟随这三项。
:::

::: algorithm alg:itof-terms (路径上的公式各项)
函数`ExpTerms`读取$[0, t]$网格上的路径，返回变化量$e^{B_t} - e^{B_0}$以及$f(x) = e^x$时@eq:itof-one的两个和。

```go file=examples/P6/itoformula/itoformula.go region=terms
for k := 0; k < n; k++ {
    e := math.Exp(b[k])          // f'(B) = f''(B) = e^B at the left end
    first += e * (b[k+1] - b[k]) // the sum of f'(B) dB
    second += 0.5 * e * h        // the sum of f''(B) dt / 2
}
```
:::

::: check chk:itof-opening
1. 普通微积分的链式法则对$B_t^3$预测什么？@eq:itof-one又加上了哪一项？
2. 为什么对于$C^1$中的路径，泰勒展开的第二个和趋于$0$？
:::

---
title: 詹森公式
---

一个次数为$n$的多项式增长类似于$|z|^n$，且有$n$个零点。对于整函数，同样的关系以较弱的形式成立：零点众多意味着增长迅速。詹森公式使这一结论精确化。它是$\log |f|$的平均值性质，由零点修正而来。

## 公式

对于$|a| < r$的莫比乌斯变换
$$ \beta_a(z) = \frac{r (z - a)}{r^2 - \bar a z} $$
有零点$a$，极点$r^2/\bar a$在闭盘$\bar D(0, r)$之外，在圆周$|z| = r$上模为$1$。事实上，对$|z| = r$有$r^2 = z \bar z$，所以$r^2 - \bar a z = z (\bar z - \bar a)$，且$|r^2 - \bar a z| = r |z - a|$。当$r = 1$时，这些映射就是@eq:conf-phi的映射$\varphi_a$。

::: theorem thm:ent-jensen (詹森公式)
设$f$在包含$\bar D(0, r)$的开集上全纯，且满足$f(0) \ne 0$，并在圆周$|z| = r$上无零点。设$a_1, \dots, a_N$为$f$在$D(0, r)$内的零点，按重数计。则
$$ \log |f(0)| + \sum_{k=1}^{N} \log \frac{r}{|a_k|} = \frac{1}{2\pi} \int_0^{2\pi} \log |f(re^{it})| \, dt . $$ {#eq:ent-jensen}
:::

::: proof
设$g = f / (\beta_{a_1} \cdots \beta_{a_N})$。$f$在圆盘内的每个零点都被因子$\beta_{a_k}$的零点抵消，因此$g$在这些点有可去奇点（@prop:cif-factor）。$\beta_{a_k}$的极点对应$g$在$\bar D(0, r)$之外的零点。圆周是紧致的，所以$g$在圆盘$D(0, R)$上全纯且无零点，其中$R > r$。由@cor:cint-log-simply-connected，在该圆盘上$g = e^{h}$，因此$\log |g| = \operatorname{Re} h$是调和函数。由调和函数的平均值定理（@thm:harm-mean-value），
$$ \log |g(0)| = \frac{1}{2\pi} \int_0^{2\pi} \log |g(re^{it})| \, dt = \frac{1}{2\pi} \int_0^{2\pi} \log |f(re^{it})| \, dt , $$
因为在圆周上$|\beta_{a_k}| = 1$。在中心$|\beta_{a_k}(0)| = |a_k|/r$，所以$\log |g(0)| = \log |f(0)| + \sum_k \log \frac{r}{|a_k|}$。
:::

::: lean thm:ent-jensen
:::

**詹森公式** @eq:ent-jensen在$f$的零点位于圆周上时也成立，此时积分是反常积分但收敛（@exr:ent-jensen-proof）。当$f$在圆盘内无零点时，它就是调和函数$\log |f|$的平均值性质。每个零点使左边增加一个正项$\log(r/|a_k|)$。

对于一个多项式，该公式简化为一条事实：$\log |z - a|$在圆$|z| = r$上的平均值为$\log \max(r, |a|)$。@fig:ent-jensen展示了一个例子，其中有两个零点在单位圆内，一个在单位圆外。

::: figure fig:ent-jensen {fig=n5-ent-jensen width=0.84 panels=2}
(a) 函数 $p(z) = (z - \frac{1}{2})(z + 0.3i)(z - 2)$ 在单位圆内的零点 $\frac{1}{2}$ 和 $-0.3i$，以及圆外的零点 $2$。(b) 函数 $\log |p(e^{it})|$ 在 $0 \le t \le 2\pi$ 上的取值及其中值 $\log 2 = 0.693$（虚线）。@eq:ent-jensen 的左边为 $\log 0.3 + \log 2 + \log \frac{10}{3} = \log 2$。
:::

## 数零点

设$n(t)$为$f$在$D(0, t)$中的零点个数，计重数。这就是零点的[计数函数]{.idx}。若零点$a_k$满足$|a_k| < r$，则当$|a_k| < t < r$时它计入$n(t)$，所以
$$ \int_0^r \frac{n(t)}{t} \, dt = \sum_{|a_k| < r} \int_{|a_k|}^{r} \frac{dt}{t} = \sum_{|a_k| < r} \log \frac{r}{|a_k|} . $$
詹森公式的形式为
$$ \int_0^r \frac{n(t)}{t} \, dt = \frac{1}{2\pi} \int_0^{2\pi} \log |f(re^{it})| \, dt - \log |f(0)| . $$ {#eq:ent-jensen-counting}
右边至多为$\log M(r) - \log |f(0)|$，其中$M(r) = \max_{|z| = r} |f(z)|$。因此，对$f$增长的控制也控制了零点的个数。@sec:ent-order把它变成@prop:ent-zero-count。

同理，若$|f| \le 1$在$\mathbb{D}$上成立，且$f(0) \ne 0$，则由@eq:ent-jensen得$\sum_{|a_k| < r} \log \frac{r}{|a_k|} \le -\log |f(0)|$，对每个$r < 1$成立。@sec:ent-blaschke用到了这个界。

## 检查公式

在圆周上取$m$个等距点，用梯形法则可算出@eq:ent-jensen右边的平均值。

::: algorithm alg:ent-jensen (詹森公式两边)
输入：多项式$p(z) = c \prod_k (z - a_k)$，其中$c \ne 0$且$p(0) \ne 0$；半径$r$，其圆周$|z| = r$上无根；以及节点数$m$。

1. 对$j = 0, \dots, m - 1$，取$z_j = re^{2\pi ij/m}$。平均值是$\frac{1}{m} \sum_j \log |p(z_j)|$。
2. 左边是$\log |p(0)|$，再加上每个满足$|a_k| < r$的根对应的$\log(r/|a_k|)$。
:::

```go file=examples/N5/products/products.go region=jensen
for k := 0; k < m; k++ {
    z := cmplx.Rect(r, 2*math.Pi*float64(k)/float64(m))
    mean += math.Log(cmplx.Abs(p.Eval(z)))
}
mean /= float64(m)
right = math.Log(cmplx.Abs(p.Eval(0)))
for _, a := range p.Roots {
    if cmplx.Abs(a) < r {
        right += math.Log(r / cmplx.Abs(a))
    }
}
return mean, right, nil
```

对于@fig:ent-jensen中$r = 1$的多项式，当$m = 8$、$16$、$32$时，平均值的误差分别为$9.9 \cdot 10^{-4}$、$1.9 \cdot 10^{-6}$、$1.5 \cdot 10^{-11}$。它们按$2^{-m}$衰减。原因在于$|a| < 1$处的级数$\log |e^{it} - a| = -\operatorname{Re} \sum_{k \ge 1} \frac{a^k e^{-ikt}}{k}$：$m$个节点的法则对$k < m$的项积分是精确的。根$\frac{1}{2}$和$2$产生的误差同为$\frac{2^{-m}}{m}$的量级。

::: check chk:ent-jensen
1. 对$f(z) = z - a$验证@eq:ent-jensen，其中$0 < |a| < r$。
2. 设$f$是整函数，且$f(0) = 1$、$|f(z)| \le e^{|z|}$。证明：对每个$r > 0$，$f$在$D(0, r)$内至多有$er$个零点。提示：用$n(r)$给出$\int_r^{er} \frac{n(t)}{t} \, dt$的下界。
3. 在证明@thm:ent-jensen的过程中，我们何时使用了$f$在圆周上没有零点这一条件？
:::
